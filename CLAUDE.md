# CLAUDE.md

Arduino library for ESP32 sensor nodes that report to
`larsi.org/api/sensors/log`. Repo root doubles as the Arduino library root
(`library.properties`, `src/`, `examples/`) -- installed by
cloning/symlinking into `~/Arduino/libraries/`, not via a build step.

## Architecture

- `SensorNodeConfig` (`src/SensorNodeConfig.*`) -- `ssids[]`/
  `passwords[]` (fixed-size arrays, `kMaxNetworks` = 3, most-recently-
  added first, NVS keys `ssid0`/`password0`/`ssid1`/...) plus
  `deviceName`/`deviceId`/`writeKey`/`logIntervalMinutes`/`reportEveryCycles`/`serverUrl`, all
  persisted via `Preferences` (NVS). `writeKey` is displayed/documented everywhere as "API key"
  (the same credential gates both writes and the read-only `config` endpoint) but keeps
  its old field/NVS-key name for compatibility with already-flashed devices -- see
  `SensorNodePortal.cpp`'s note at the API key form field. `reportEveryCycles` (1-12, default 1)
  drives `SensorNode::log()`'s own flush cadence (see the RTC ring buffer section below) and
  also rides along on `provision()`'s POST body so the server can size `zeus_minutes` to match.
  `serverUrl` (default `"https://larsi.org/api/sensors/"` via `loadSensorNodeConfig()`'s
  `getString()` default; the saved value is the real base address, used as it is -- the
  firmware knows nothing about larsi.org's layout, Lars 2026-11-24: anyone may run their own
  server. A reflash keeps NVS, so moving existing nodes to a new URL means the portal: the
  examples' `kFirmwareVersion` was bumped for that the same day) is the base URL `log()`/`provision()` build their requests against --
  `parseServerUrl()` (`SensorNodePortal.h`) splits it into a bare hostname and a base path
  guaranteed to end in `/`, discarding whatever scheme was typed (this library always connects
  over TLS on port 443 regardless -- no port-override support). There's no separate device-
  location field -- `deviceName` (free text) is what distinguishes multiple devices at one
  station.
- `SensorNodePortal` (`src/SensorNodePortal.*`) -- open AP + captive
  portal (`WebServer` + `DNSServer` catch-all). `runSensorNodeSetupPortal()` blocks
  forever and restarts the device on successful submit; it runs on first setup (nothing saved), for
  a firmware-version bump and from the button. While saved networks are unreachable the portal
  runs in the background instead (see Reconnect below). `buildFormPage()`
  pre-fills device name/id/API key/log frequency/report frequency/server URL from the
  existing config (loaded fresh each render), since the common reason
  the portal is running at all is that the node moved somewhere new --
  only the network fields need filling in (the password field is a
  deliberate exception, see below). Device Name is required (`required`
  client-side, rejected with 400 in `handleSave()` if empty after
  `trim()` server-side too) and defaults to `"Weather " + macSuffix()`
  when nothing's saved yet, so a fresh device is never left with a
  blank/generic name -- `macSuffix()` (last 6 hex digits of the MAC,
  shared with the AP name below) is the one piece of per-device
  uniqueness available before the user's typed anything. `handleSave()` starts from the
  existing config too (not a blank one) and calls
  `addOrUpdateNetwork()`, which shifts the new network to the front and
  drops the oldest once all `kMaxNetworks` slots are full, or updates
  in place if the submitted SSID matches an already-known one -- but
  only if the submitted password is non-empty; a blank password on an
  already-known SSID leaves the saved one alone (a blank password on a
  genuinely new SSID is still saved as-is, for a real open network).
  Without this, resubmitting the form just to change the device
  name -- the password field is never pre-filled -- would
  silently erase a working Wi-Fi password.
- `SensorNode` (`src/SensorNode.*`) -- the class sketches use.
  `begin()` tries each known network in turn (the portal only if nothing is saved; otherwise it
  returns unconnected and `idle()` keeps retrying), then resolves the server and syncs the clock via
  NTP. `log()` sends `device` and `data` as separate form fields per the
  wire protocol (see `https://larsi.org/api/sensors/` in the
  main site repo) and writes it as a raw HTTP/1.1 request directly to a
  `WiFiClientSecure` (see Networking below for why, not `HTTPClient`).
  `log()` takes `(SensorNodeChannel[], float[])`, not just a plain
  `float[]`. `values` is zipped *positionally* against `channels`
  (`values[i]` is `channels[i]`'s reading) -- not matched up by id --
  so it can pick up each entry's `id` (for wire position) and
  `decimalPlaces` (for rounding) straight from the matching
  `SensorNodeChannel` instead of the caller repeating either at the
  call site. Internally `log()` builds its own `float[16]`/
  `decimalPlaces[16]` (NaN-filled, id-indexed) from the zip before
  buffering it (see the RTC ring buffer paragraph below) -- that's
  what lets a sketch skip hand-padding `NAN`s up to a gap like channel
  15 (`examples/BME280Node` with `kLogBattery`: channels 0-3 then the battery
  on 15 -- no channels 4-14 to write out by hand). A call where every entry not
  marked `battery` (`SensorNodeChannel::battery`, set by `SensorNodeBattery::channel()`)
  is NAN returns before buffering anything (battery alone doesn't count as a reading; an
  all-NAN call likewise), so a node with dead sensors goes stale on the server instead of
  staying "alive" on its battery. Keyed to the flag, not to channel 15, since a sketch that
  doesn't log the battery may use 15 for a sensor. A flush always
  serializes all 16 ids per queued entry, not just up to the highest id used that call -- the
  log endpoint's per-entry parsing already treats a trailing empty field the same as a missing
  one, so this is wire-compatible, just a few bytes larger. `values` can also
  be shorter than `channels`, to report only the first several without
  slicing `channels` itself. The zip being positional (not id-keyed)
  is a real trade -- reordering `channels` without updating every
  `values` list built against it would silently misfile a reading onto
  the wrong channel, not just look wrong somewhere -- but it's the
  same trade already made for the OLED's `printReadings()` (below), so
  this doesn't introduce a new kind of fragility, just extends the
  existing one from display-only to the actual logged data. `channels`
  is typically the same list passed to `provision()`, but doesn't have
  to match exactly -- `log()` only reads it for `id`/`decimalPlaces`
  lookups.
  `SensorNodeChannel` also carries `label = ""` and `decimalPlaces = 1`
  (most hobby-grade sensors' real accuracy backs up one decimal place,
  not two) -- `provision()` never reads either (only `id`/`sensor`/`property`/
  `unit` go on the wire), they exist so a sketch's one per-channel
  table can feed both `provision()`'s identity and `log()`/a display's
  formatting (`examples/BME280Node`: `kChannels[i].label`,
  `kChannels[i].decimalPlaces`, `kChannels[i].unit`, all read by a
  local `printReadings(values)` helper that walks `values` zipped
  against `kChannels` the same way `log()` does, printing one OLED
  line per entry) instead of a second list kept in sync by hand at the
  same index. `label` exists separately from `property` because
  `property` is meant for the server/reports and can run long
  (`"Dew Point Temperature"`), too long for the 128x64 OLED's
  default-font grid (21 columns x 8 rows at `setTextSize(1)`).
  `provision()` posts the device name/id/`reportEveryCycles`, this device's full MAC
  (`WiFi.macAddress()`, colons stripped -- the server can't see a remote client's link-layer
  address itself, so this is the one field firmware has to carry over explicitly), and a
  `channel_id,sensor,property,unit` list (`SensorNodeChannel[]`, one entry per channel --
  fixed per sketch in every example except `DS18B20GridNode.ino`/`OneWireNode.ino`, which build
  their list at runtime from a fetched grid config, see below) to `provision` -- gated by `needsProvisioning()`
  (`SensorNodeConfig`'s `provisionPending` NVS flag), not called
  unconditionally every boot: it can't run from inside the portal
  itself (the device isn't online as a station yet at that point), so
  `handleSave()` just marks the flag and the sketch checks it after
  the reboot's `begin()` reconnects -- `if (node.needsProvisioning())
  node.provision(kChannels);`, right after `begin()`, before the first
  `log()`. Server-side it's a non-empty upsert (creates the row if
  missing, otherwise updates only the fields this call actually sent a
  non-empty value for), not a pure create-once, which is what makes it
  safe to call outside `needsProvisioning()` too if ever needed -- just
  redundant once already confirmed. A blank `name=` never blanks out a
  device name set by hand server-side, but a real device
  name/sensor/property/unit this call reports does overwrite whatever
  was there. A confirmed response (`"Provisioned"` in the body) clears
  the pending flag; anything else (no connectivity, server error)
  leaves it set so the next boot's `begin()` gets another attempt --
  see `SensorNode::provision()`. Both `log()` and
  `provision()` share a `postToServer(host, path, body)` helper for the
  connect/write/read boilerplate; `connectToServer()` factors out just the TLS
  connect-with-one-retry step, in case a future caller besides `postToServer()` needs it.
  `SensorNode::fetchConfig()` POSTs `key`/`device` (the same auth every other
  endpoint uses -- POST, not GET, so the API key never ends up in the access log) to the
  server's `config` endpoint and returns just the response body via `extractBody()` (empty on
  any failure, including a non-200 status -- unlike `log()`/`provision()`, which just
  substring-search the full raw response, this caller needs clean content with no stray header
  bytes). A plain fetch for a sketch that needs its own server-hosted config beyond
  `provision()`'s fixed fields, e.g. `DS18B20GridNode.ino`/`OneWireNode.ino` fetching their
  per-deployment ROM-ID grid layout from `api/sensors/config.php` (`larsi-org/html` repo) -- that
  endpoint resolves `key` to a prefix server-side the same way `log.php`/`provision.php` do, so
  the device itself never needs to know its own prefix. Doesn't touch NVS or any persisted
  state, unlike `log()`/`provision()`. `sanitizeHostname()` derives the
  network hostname from `deviceName` (letters/digits/hyphens only,
  runs of anything else collapsed to one `-`) -- `deviceName` stays
  free-text and unsanitized everywhere else (`provision()`'s `name=`,
  reports), since `WiFi.setHostname()` is the only consumer that
  actually needs the restricted shape. `openPortal()` is a thin
  wrapper around `runSensorNodeSetupPortal()` -- an on-demand way to
  reach the portal (pre-filled, nothing erased) without going through
  `resetConfig()`'s full wipe first. `checkPortalButton(pin,
  wipeHoldMs)` is what both examples actually call at the top of
  `setup()`: reads `pin` (`INPUT_PULLUP`) and picks between the two
  by hold duration -- short calls `openPortal()`, past `wipeHoldMs`
  calls `resetConfig()` instead (letting the `begin()` right after
  fall into the portal blank) -- same reset-pin button doing both
  jobs, no second pin needed, same pattern as a router's reset button.
  This one method is the only thing extracted into the library so far
  from what was originally per-example boilerplate; `Serial.begin()`/
  `delay(1000)` and the `provision()` call (gated on
  `needsProvisioning()`) are left in each sketch on purpose (baud rate
  and channel list are legitimately per-sketch).
  `checkPendingCommand()`/`applyPendingCommand()` are the client half of
  the server's one-shot `device.pending_command` test mailbox
  (`larsi.org/api/sensors/`'s `Command:`/`pending_command` docs): `log()` parses
  a confirmed response's optional `Command: ...` line and persists it (free functions
  `pendingCommand()`/`setPendingCommand()`/`clearPendingCommand()` in
  `SensorNodeConfig.*`, deliberately not routed through the `SensorNodeConfig` struct/
  `config_` -- same reason `firmwareVersionChanged()` is a free function, see below);
  `applyPendingCommand()` (called from `loop()`, right after `log()`) is a small allowlist
  of commands that don't need `begin()` to have connected -- currently just
  `"scan_i2c"` (sweeps every I2C address, `Serial.printf`s whatever
  ACKed, `clearPendingCommand()`s itself, returns -- see `scanI2CBus()`, an anonymous-
  namespace helper needing `SensorNode.cpp`'s only `#include <Wire.h>`, since `Wire.begin()`
  is always the sketch's own job, e.g. `BME280Node.ino`). Deliberately
  Serial-only, never reported back to the server: it's a bench-testing aid for whoever's
  physically at the device with a serial connection already open (see
  [[bench-test-serial-only]]), so there's no reason to round-trip the result anywhere.
  `"open_portal"` restarts the device instead (still inside `applyPendingCommand()`),
  without clearing the flag first; `checkPendingCommand()` (called from `setup()`,
  alongside `checkFirmwareVersion()`, before `begin()`) is what that restart actually
  reaches -- it's the only value *it* recognizes too, and it clears the flag and calls
  `openPortal()`. This split -- an allowlist of immediate commands in
  `applyPendingCommand()`, one deferred command in `checkPendingCommand()` at the next
  boot -- is deliberate: `checkPendingCommand()` mirrors `checkFirmwareVersion()`'s
  defer-to-next-boot shape because a command needing to run *before* `begin()` connects
  (`open_portal` today; simulating a network outage is the standing example of a future
  one) has no other way to do that, while a command like `scan_i2c` that doesn't share
  that constraint gets to skip the reboot round-trip entirely.

  **Anything neither method recognizes is left completely untouched.** This makes
  `pendingCommand()`/`setPendingCommand()`/`clearPendingCommand()`
  (`SensorNodeConfig.h`) a general extension point: a sketch owns its own command name
  entirely, checking/clearing it itself (typically right after `applyPendingCommand()` in
  `loop()`), so a sketch-specific dependency never has to touch this library at all -- e.g.
  `OneWireNode.ino`'s `scan_1wire` command needs the third-party `OneWire` library, and since
  Arduino compiles every `.cpp` under `src/` regardless of what a sketch `#include`s (the same
  reason `SensorNodeBattery` already applies to every sketch, see above), baking `scan_1wire`
  into this library the same way as `scan_i2c` would force `OneWire` onto every sketch using
  `SensorNode`, not just ones with a 1-Wire bus -- unlike `Wire`/I2C, `OneWire` doesn't ship
  with the ESP32 core, so this is a real added dependency, not a free one. (Worth noting
  separately: `OneWire`'s current published release, 2.3.8, doesn't compile on ESP32-C6 at
  all -- the fix is on GitHub `main` but not in a tagged release, so a sketch using it on C6
  needs to install from GitHub directly rather than Library Manager.) The
  trade-off of leaving unrecognized commands alone: a command nothing ever claims (a typo, or
  one written for firmware that predates it) doesn't self-clear -- it sits in `pending_command`
  until someone notices and clears it by hand. Acceptable since this mailbox is a manually-
  triggered testing aid, not high-volume traffic.

  **RTC ring buffer** -- `log()`'s actual buffering implementation. A
  fixed-size ring (`RTCRingSlot slots[64]` -- `{uint32_t epoch; float values[16];}`, sized
  to the worst case regardless of what a given sketch actually reports) lives in an
  anonymous-namespace `RTC_DATA_ATTR` struct in `SensorNode.cpp`, alongside `head`/`tail`
  (ever-increasing `uint32_t` counters, not pre-masked -- a slot's real index is
  `counter & 63`) and a `magic` canary. `RTC_DATA_ATTR` survives deep sleep only
  (`esp_attr.h`: "keep its value during a deep sleep / wake cycle"; only `RTC_NOINIT_ATTR`
  keeps it "after restart"), which is what makes this the piece that lets a later deep-sleep
  sketch be a drop-in rather than a rework -- but **every reset empties it**: power-on, a
  reflash, a crash, and the library's own `ESP.restart()`s (30 min offline, 30 min of server
  silence). Seen 2026-12-07: the Office node restarted after the outage and sent none of its
  queued readings; device 0 lost its queue when reflashed. `ensureRingInitialized()`
  is the guard: if `magic` doesn't match the expected constant, `head`/`tail` reset to 0
  before anything reads them, so a cold boot never mistakes undefined RTC memory content
  for real ring state -- the flip side is that a physical reflash silently drops whatever
  was still queued, an accepted trade-off rather than something to engineer around.
  Every `log()` call pushes the current reading at `slots[head & 63]` and increments
  `head` unconditionally, *before* deciding whether to attempt a network flush -- so a
  reading is durably queued even on a wake that doesn't flush, or where the flush fails.
  If the push leaves the ring over capacity (`head - tail > 64`), the same write path also
  increments `tail` -- there's deliberately no separate consumer-side bookkeeping to keep
  `tail` valid; the one place that produces an overflow is the one place that corrects it.
  Flush cadence reuses `head` itself as the wake counter (`head % reportEveryCycles == 0`)
  instead of a second counter, since exactly one push happens per call; `reportEveryCycles
  == 1` (the default, and every device's setting until re-provisioned otherwise) flushes
  every single call, identical to `log()`'s pre-buffering behavior. A flush walks every
  slot from `tail` to `head`, building one request with repeated `data[]=`/`e[]=` pairs
  (`e[]` = the slot's own epoch, the batched wire form `larsi.org/api/sensors/` documents)
  -- `tail` only advances to `head` once the response confirms `"Data logged"`; a failed
  or skipped flush leaves `tail` alone, so the next flush attempt naturally resends the
  whole backlog combined with whatever's accumulated since, with no separate retry path.
  A flush the server logged but whose answer was lost is resent too; absolute times make
  that harmless, since the server skips a channel's value at a time it already has (the
  older `t[]` ages turned into times a second or two off and could log it twice). A `log()` call that pushes
  but doesn't attempt a flush that wake returns `true` (queued, not sent) rather than the
  pre-buffering "server confirmed" meaning -- no example sketch reads `log()`'s return value
  (they all discard it: `node.log(...)` as a bare statement in every `loop()`).

  **Sleep -- not yet implemented.** The ring
  buffer above exists specifically to make this a drop-in later, but "add sleep" isn't
  one swap-in -- there's a real choice of *how much* to sleep, not yet resolved:
  (1) WiFi modem-sleep only (`WiFi.setSleep(true)`) -- radio naps between beacons, CPU
  keeps running, no reboot, smallest win since the CPU's own idle draw still dominates;
  (2) light sleep (`esp_light_sleep_start()`) -- CPU halts between wakes, RAM retained,
  no reboot, `loop()` just resumes where it left off, WiFi association can often survive
  it; (3) deep sleep -- everything but the RTC domain powers off, lowest power by far, but
  the chip *reboots* on every wake (no persistent `loop()` -- every cycle is a fresh pass
  through `setup()`, which is exactly why the ring buffer lives in `RTC_DATA_ATTR` and not
  a plain global) and pays full Wi-Fi reassociation (scan/connect/DHCP/NTP) every wake,
  amortizing fine at 5+ minute intervals but wasteful at 1-minute ones. Deep sleep is the
  most likely real target given this is battery-powered (the whole reason
  `SensorNodeBattery`'s SOC channel exists) and light/modem sleep leave the CPU's own draw
  on the table, but nothing is decided -- don't assume deep sleep without checking back.
  `checkPortalButton()` only runs once, at the top of `setup()` --
  holding the pin while the device is already looping does nothing;
  it has to be held through an actual reset (button press or power
  cycle) so `setup()` re-reads it. `kResetPin` in both examples is
  GPIO2, not arbitrary: on the SparkFun ESP32-C6 Thing Plus, GPIO9 is
  the chip's boot-mode strapping pin *and* the board's onboard BOOT
  button -- holding it through a reset sends the chip into USB
  download/bootloader mode instead of running any application code at
  all. Per Espressif's ESP-IDF docs, GPIO4/5/8/9/15 are the
  ESP32-C6's only strapping pins (note: this is *not* the same set as classic ESP32, which
  also treats GPIO0 as a strapping pin -- C6/S3/C3 don't). GPIO12/13 are USB D-/D+ (the same
  USB-JTAG connection used for flashing/serial), GPIO6/7/11/18-23 are
  tied to the Thing Plus's onboard Qwiic/battery-gauge/microSD/RGB LED,
  and the Qwiic Pocket Dev Board only breaks out GPIO2/3/4/5/16/17/18/19
  to headers at all -- GPIO2 and GPIO3 are the only pins free of every
  reservation on both boards, so that's the one to keep using as new
  board variants get added. `INPUT_PULLUP` is already set in code, no
  external resistor needed.

- `SensorNodeBattery` (`src/SensorNodeBattery.*`) -- thin wrapper around
  SparkFun's `SFE_MAX1704X` for the MAX17048 fuel gauge that's on the
  board itself (not a plug-in sensor like BME280, so it lives in `src/`
  rather than an example sketch). Logging it is optional (2026-11-24, Lars: on
  USB-powered nodes the value barely moved and nothing charted it): each example has
  `kLogBattery` (false); `logBattery` = `kLogBattery` and `battery.begin()` found the
  meter, decided in `setup()` before `provision()` (Lars: no meter = no battery logging
  and no provisioning). Only then does a sketch add `SensorNodeBattery::channel()`
  (channel 15, `kSocChannel`) and the SOC value; it always reads the SOC for the OLED
  icon, which is not drawn when the reading is NAN (no meter). With it off, channel 15 is free: the grid sketches then take 16
  probes (`kMaxProbes`/`kMaxTotalProbes`). See README.md. Because this is compiled unconditionally as
  part of the library (Arduino builds every `.cpp` under `src/`
  regardless of what a sketch `#include`s), the "SparkFun MAX1704x Fuel
  Gauge Arduino Library" dependency now applies to every sketch using
  `SensorNode`, including ones like `examples/BasicNode` that don't
  touch the battery channel at all -- a real departure from the
  library's "bring your own sensors, no other dependencies" stance
  everywhere else, accepted because the chip itself is on-board
  hardware rather than an optional peripheral. `readSOC()` clamps to
  100% -- the MAX17048's own SOC estimate regularly overshoots past
  100% while charging (a known quirk of its ModelGauge algorithm, not
  a bug in this wrapper or upstream `SFE_MAX1704X`), and every sketch
  logs the raw return value straight to the `log` API, so
  clamping here is the one place that fixes it for every device.

## Networking

- **DNS** (`SensorNode::resolveServerIp()`) parses `config_.serverUrl` into `serverHost_`/
  `serverBasePath_` (see `parseServerUrl()`, `SensorNodePortal.h`) every call -- cheap, pure
  string work, no I/O -- but only actually resolves `serverHost_` via `WiFi.hostByName()` and
  caches the result in `serverIp_`, resolving again only when nothing is cached -- deliberately not every
  `log()` call, since `NetworkManager::hostByName()` doesn't take the TCPIP core lock lwIP
  requires (`arduino-esp32` issue #10526) and can hang or
  crash under load. If DNS starts failing/crashing again, fall back to hardcoding the resolved
  IP and passing `serverHost_` to `connect()` only for TLS SNI/the HTTP Host header.
  `postToEndpoint()` (behind `log()`, `provision()`, `fetchConfig()`) drops the cached address
  when a POST gets no connection, so the next call resolves again: a router whose internet is
  not up yet can answer every name with a placeholder (the batcave's ASUS answers 10.0.0.1), and
  nodes boot faster than the router and modem after a power cut, so before this a node could
  keep the placeholder until a restart (seen 2026-12-07 on all three batcave nodes). Private
  answers are not refused: a server may run on the LAN. Proven in a real power cut the same
  night: the node with this code got the placeholder, queued two readings and sent them about
  ten minutes after the internet came back, with no reset; the two nodes on the old firmware
  stayed silent until they were power-cycled.
- **Reconnect and the background portal** (`begin()`, `service()`, `idle()` in `SensorNode.cpp`;
  `start/service/stopSensorNodePortal()` in `SensorNodePortal.cpp`). `begin()` runs the portal
  blocking only when nothing is saved; with saved networks that all fail it returns unconnected,
  and `log()` returns false while Wi-Fi is down (readings queue in the ring). `service()` owns
  every reconnect (auto-reconnect is switched off so two never race): non-blocking attempts per
  saved network (`connectTimeoutMs` each), then a pause that doubles 5 s -> 5 min with 25% jitter.
  After 60 s offline it starts the portal in the background (AP_STA, so station retries go on);
  it stops once connected unless `sensorNodePortalBusy()` (a phone on the AP active in the last
  5 min, or a save pending), and reconnect attempts pause while it is busy. After 30 min offline
  with nobody on the portal it `ESP.restart()`s (which empties the RTC ring, see above). The same restart follows
  30 min of `log()` flushes that never reached the server while Wi-Fi was up
  (`noteServerReached()`: no clock, no DNS or no connection; any answer, an error status too,
  clears it, and so does a reconnect). The device cannot tell
  "moved" from "router down", and does not need to. The firmware-version portal
  (`checkFirmwareVersion()`) and the button portal stay blocking: no sensors run while they are up.
  Sketches end `loop()` with `node.idle(ms)` instead of `delay(ms)` (idle ticks 200 ms, 5 ms while
  the portal is up); a plain `delay()` still works but never reconnects. `waitForWifi()` is for
  sketches whose `setup()` needs the network (`fetchConfig()` in OneWireNode/DS18B20GridNode).
  Readings made before the clock is set carry seconds-since-boot; `syncTime()` shifts them onto the
  real timeline by the clock's jump, and `log()` will not flush until the clock is set (TLS needs
  the date anyway). If the ring is ever made to survive a restart, unsynced entries from the
  previous boot would be shifted by the new boot's jump and be off by up to the previous uptime. Deep sleep is still
  unimplemented; the portal/idle design only needs the node awake while offline.
  **Status for displays:** the library has no OLED dependency; it pushes a `SensorNodeStatus`
  (`SensorNodeStatus.h`: connected, portal, ip - the AP's address while the portal is up, else the
  LAN address - rssi, downSeconds, `level()` 1-3) to a callback set with
  `setSensorNodeStatusCallback()`, only when something visible changed (down time at 5 s steps for
  the first minute, then minutes). The blocking portals publish too, which is why the three OLED
  sketches now initialize `Wire` and the OLED at the very top of `setup()` (title read straight
  from NVS via `loadSensorNodeConfig()`) and register the callback before `checkFirmwareVersion()`.
  Each sketch carries a duplicated-by-design copy of the bottom-row drawing (`paintStatus()`, y 56):
  address in chars 1-15, a 3-char note at x 90 (`AP` or the time offline), and a 17 x 7 Wi-Fi icon
  at x 110 (`kWifiIcon`: digit = lowest signal level that draws the pixel; crossed out by a 2 px
  slash with a 1 px gap when offline). Every redraw that clears the screen must call
  `paintStatus()` before `oled.display()`. `DS18B20GridNode` is capped at 6 probes per column so
  title + 6 probe rows leave row 7 for this.
- **`HTTPClient` is deliberately not used.** `log()` writes a raw
  HTTP/1.1 request straight to the socket immediately after
  `connect()` instead (`rawHttpRequest()`) -- on this hardware, the
  time `HTTPClient` takes between `connect()` succeeding and actually
  writing the request (constructing the object, `addHeader()`, etc.)
  was enough for the connection to get closed before a byte went out.
  Don't reintroduce `HTTPClient` here without retesting on hardware.
- If a connectivity symptom looks like "first network
  operation after boot fails, then things half-work," check the
  router/AP before chasing firmware-side theories -- that pattern
  can be a dead router, not code.

## TLS

`SensorNode.cpp` verifies against a curated 5-root CA bundle
(`src/CertBundle.h`, via `WiFiClientSecure::setCACertBundle()`
+ `connect()` with a null `CA_cert` so it falls through to the bundle
path -- see `ssl_client.cpp`'s `rootCABuff != NULL` / `useRootCABundle`
branching if that ever needs re-verifying against a core update), rather than
a single pinned cert (breaks the instant larsi.org's certificate provider changes) or a
full public-CA-store bundle (~55KB of cert data plus ~71KB of extra linked code overflows
this device's flash budget). That
header has the full reasoning, the five CAs picked and why, and --
important if flash pressure ever forces trimming the bundle back
down -- the order to remove them in. Don't hand-edit the byte array
there; regenerate it per that header's instructions.

The curated 5 -- ISRG Root X1 (Let's Encrypt), GlobalSign Root R46,
USERTrust RSA Certification Authority (Sectigo), Go Daddy Root
Certificate Authority - G2 (current), DigiCert Global Root G2 --
cover ~94% of the web by W3Techs' market-share survey at a cost of
~2.8KB data + the ~71KB fixed bundle-support overhead, landing at 97%
flash on `BME280Node`.

## Conventions

Same discipline as the `larsi-org/html` repo this device reports to:
MIT license, no `Co-Authored-By` in commits, README covers usage and
API, this file covers architecture/non-obvious decisions for future
sessions.

## Open: a queue that survives restarts (Lars is deciding, 2026-12-07)

The obvious change is `RTC_NOINIT_ATTR` for `rtcRing` plus a sanity check of `head`/`tail`
when `magic` matches (at power-on the memory holds random bits). Lars wants to think it through
first, mainly the age of queued readings: a queue kept across restarts must not report really
old values, and entries queued before the clock was set carry seconds-since-boot, which a later
boot cannot place on the timeline. Not built.
