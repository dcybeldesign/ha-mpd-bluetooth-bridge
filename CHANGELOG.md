# Changelog

## 2.5.8
- Reduced redundant Bluetooth status queries by briefly caching BlueZ
  responses for the pairing page and each speaker monitor. The cache is
  short-lived (about two seconds); pairing actions invalidate the page cache,
  and sink-removal events remain event-driven.
- The pairing page now polls less often while its tab is hidden and refreshes
  immediately when the tab becomes visible again.
- The source build of `gmrender-resurrect` now uses available CPU cores for
  parallel compilation.

## 2.5.7
- Successful MQTT battery sensor publishes are logged by topic in the add-on
  log, without logging credentials or message payloads.
- Battery sensors now use MQTT discovery and are registered Home Assistant
  entities, visible under Settings → Devices & services → Entities and
  configurable from the UI.
- Configure the MQTT broker host and, if required, port and credentials in
  the add-on options. Discovery and state messages are retained so entities
  and values survive Home Assistant Core restarts.

## 2.5.6
- Improved battery sensor recovery after a Home Assistant Core restart.
  The add-on now watches availability of the Core states API and republishes
  cached battery states as soon as Core is available again, instead of
  waiting for the next Bluetooth polling interval.

## 2.5.5
- The pairing page now shows a Bluetooth-connected icon for connected
  speakers and a Bluetooth-off icon when they are disconnected or paused.
- Added battery reporting for Bluetooth devices that expose BlueZ's
  `Battery1` service. Each compatible configured speaker gets a
  `sensor.<mac>_battery` state in Home Assistant with the standard battery
  device class and percentage unit. The battery is also shown in the
  pairing page and is unavailable while the speaker is disconnected.
  It is not a native integration entity: it cannot be renamed from the
  Home Assistant UI and disappears after a Home Assistant restart until the
  add-on publishes it again on the next update.
  Devices that do not report battery percentage are left unchanged.
  Parsing now handles formats such as `0x50 (80)` and rejects out-of-range
  values.
- This uses the add-on's new `homeassistant_api: true` permission to publish
  battery states through Home Assistant's Core states API.

## 2.5.4
- When a speaker is switched off, its music is now cut within a fraction of a
  second instead of playing on another speaker for a few seconds. The add-on
  now listens for the speaker's audio output disappearing and stops that
  speaker's player at once. Reported in
  [#13](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/13).
- The player now comes back as soon as the speaker's audio output returns,
  instead of up to `reconnect_interval` seconds later. Playback has to be
  started again, including after a very short Bluetooth drop.
- This covers the DLNA media players. Playback through MPD is not concerned.

## 2.5.3
- Each line a speaker's player writes to the log now starts with the
  speaker's name, for example `[Jabra SPEAK 810] ...`. With several
  speakers you can now tell which one is playing what. The playback
  position, written once per second, is no longer logged, which makes the
  log much shorter. Added to help with
  [#13](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/13).

## 2.5.2
- Fixed music for one speaker coming out of another one. When a Bluetooth
  speaker connects or disappears, PulseAudio can move a playing stream to
  another output, and the stream stayed there. The add-on now moves each
  speaker's stream back to its own speaker (checked every 3 seconds) and
  stops the renderer of a speaker that has just disappeared within a few
  seconds instead of up to `reconnect_interval` seconds, so its stream is
  no longer played by another speaker meanwhile. Reported in
  [#13](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/13).
- Each speaker now has its own volume memory in PulseAudio. Until now every
  speaker's player shared a single remembered volume, so the volume set on
  one speaker could be applied to another one (a stream starting at 16 %
  and sounding almost silent, or the volume following another speaker). The
  first time a speaker plays after the update it starts at `renderer_volume`.
- The log no longer says "connected" for a speaker that is switched off. It
  checks that the speaker is really connected first and otherwise logs that
  it did not connect.

## 2.5.1
- **Set as primary** no longer drops the previous primary speaker. It stays
  configured as an extra speaker, so changing the primary speaker in the
  pairing page doesn't make another speaker vanish from **Configured
  speakers**. The confirmation dialog says so. Until now the previous
  primary was replaced and had to be scanned and added again. Reported in
  [#8](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/8).

## 2.5.0
- Added **Pause** and **Resume** for each configured speaker in the pairing
  page, so another device, such as a phone already paired with the speaker,
  can use it without unpairing it from the host. Pause disconnects the
  speaker, keeps its pairing, refuses any reconnection from it and stops
  the add-on from reconnecting it; its `media_player` becomes unavailable
  meanwhile. Choose after how many minutes the add-on reconnects by itself,
  or `0` to wait for **Resume**. A pause never survives an add-on restart.
  See [Letting another device use a speaker](README.md#letting-another-device-use-a-speaker-pause).
  Suggested in
  [#8](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/8).
- The pairing page now follows your browser's language: French or English
  (English when yours isn't available). Texts come from built-in
  dictionaries, nothing is sent to an online translation service, and the
  page's messages are translated too, including pairing errors. Add
  `?lang=fr` or `?lang=en` to the page's address to force a language.
  Another language can be added by contribution with a new dictionary at
  the top of `webui/www/index.html`.

## 2.4.3
- The pairing page now confirms Secure Simple Pairing prompts by itself.
  Some speakers ask the host to confirm a number even though the page
  registers as a headless device, and the page never answered, so pairing
  ended with `AuthenticationTimeout`. The page now watches the pairing
  session and answers "yes" when a confirmation is requested. A PIN code
  request is still not answered and still needs the manual procedure.
  The page's error message for `AuthenticationTimeout` and
  `AuthenticationFailed` now also mentions that the speaker may be waiting
  for a confirmation or PIN code, and the README troubleshooting section
  explains it. Reported in
  [#7](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/7).
- Added a **Forget** button on each speaker in the pairing page's
  "Configured speakers" section, so a configured speaker can be unpaired
  from the page without scanning first. It warns you when the speaker is
  still configured in the add-on. Suggested while discussing
  [#8](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/8).
- Fixed the pairing page listing a speaker as still paired and connected
  right after Forget (the list was refreshed before Bluetooth had finished
  removing it).
- Fixed a stray "Name shown in Home Assistant" field showing up in the
  Forget confirmation of the pairing page, where no name is needed.

## 2.4.2
- Added a **`renderer_volume`** option (1-100, default `100`) setting the
  volume level each speaker's `media_player` starts at, as shown by its
  volume slider in Home Assistant. Since 2.4.1 the renderer is restarted
  every time a speaker reconnects, and it always came back at 100%, so a
  volume you had lowered jumped back up each time the speaker was
  switched off and on again. Set it to the level you want (for example
  `50`) and the `media_player` now starts there on every start and
  reconnect. The default of `100` keeps the previous behavior, so nothing
  changes unless you set it. It is separate from `default_volume`, which
  still only concerns the speaker's PulseAudio sink. Reported in
  [#9](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/9).

## 2.4.1
- Fixed the native `media_player` entity staying "available" in Home
  Assistant even after its speaker disconnected. The DLNA renderer used
  to keep running regardless of the Bluetooth connection, so Home
  Assistant kept seeing a device that answered, just with nothing to
  play. Each speaker's renderer now stops as soon as a disconnect is
  detected and restarts once the speaker reconnects, so the entity
  reflects the real connection state. This only covers the native
  `media_player` (DLNA); the optional MPD server is the add-on's main
  process and can't be stopped the same way without stopping the add-on
  itself. Reported in
  [#6](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/6).
- Going back to "available" after a reconnect can be slow, or need a
  full Home Assistant **Core** restart, the same discovery limitation
  already described for a newly added speaker, see
  [Multiple speakers](README.md#multiple-speakers).

## 2.4.0
- Added a **pairing page**, contributed by [@cddu33](https://github.com/cddu33)
  in [#4](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/pull/4)
  (ingress, administrators only): scan for nearby Bluetooth Classic audio
  devices, pair, trust and connect a speaker, then set it as the primary
  speaker or add it as an extra one. Open it with **Open Web UI** on the
  add-on's Info tab, or turn on **Show in sidebar** there to get a
  **Bluetooth Audio** panel in the sidebar. The add-on writes the chosen
  speaker into its own configuration through the Supervisor
  API and restarts by itself. First-time setup no longer needs the
  Terminal & SSH add-on and a `bluetoothctl` session; that manual
  procedure stays documented as a fallback, for speakers that ask for a
  PIN code, see [Pairing your speaker](README.md#pairing-your-speaker-first-time-setup).
- `bluetooth_mac` can now be left empty: the add-on then starts in setup
  mode (pairing page only, no MPD or `media_player` yet) instead of
  failing config validation.
- The pairing page's web server (busybox `httpd`) listens only on the
  internal Supervisor network and only accepts Home Assistant's ingress
  proxy: with `host_network`, it would otherwise be reachable,
  unauthenticated, from the whole LAN. No additional Supervisor API
  permission is requested (`hassio_api` stays off).
- Added the missing `extra_speakers` description to the Configuration tab.
- Fixed the monitoring loop reporting a connected speaker as disconnected
  every ~30 seconds, then retrying a connection that could only fail. The
  `bluetoothctl` and `pactl` outputs are now captured before being
  searched: piping them into `grep -q` under `pipefail` could make a
  line that was there read as missing.
- Each speaker's native `media_player` now listens on a fixed port: the
  primary speaker always on 49494, as before in practice, and each extra
  speaker on a port derived from its MAC address. Until now, the port
  went to whichever speaker started first, so after a restart with
  several speakers a Home Assistant entity could end up on the wrong
  speaker. Changing the primary speaker still moves the primary entity to
  the new primary speaker, see
  [Multiple speakers](README.md#multiple-speakers). When updating from
  2.3.0, each extra speaker moves to its new port once; its existing
  `media_player` entity follows it on its own, with nothing to
  reconfigure.

## 2.3.0
- Added multi-speaker support
  ([GitHub issue #3](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/3)):
  a new `extra_speakers` option (list of `{mac, name}`, editable straight
  from the Configuration tab, no YAML needed) lets you register
  additional Bluetooth speakers alongside the primary one. Each gets its
  own independent Bluetooth connection/monitoring loop, its own
  PulseAudio sink, and its own native `media_player` entity, so you can
  pick which speaker a given stream goes to. This is independently
  selectable outputs, not synchronized multi-room playback — see
  [Multiple speakers](README.md#multiple-speakers). MPD stays attached to
  the primary speaker only. Tested end-to-end on real hardware (two
  speakers, two independent simultaneous streams, verified through both
  Home Assistant and Music Assistant).

## 2.2.0
- Fixed a real-world failure mode reported via
  [GitHub issue #1](https://github.com/dcybeldesign/ha-mpd-bluetooth-bridge/issues/1):
  the speaker's PulseAudio sink could stay muted or at 0% volume
  indefinitely (even across reboots) with no visible error, if nothing
  else on the system had ever set it — the add-on never touched sink
  volume/mute itself, only the `a2dp_sink` profile (see 2.0.1). The
  monitoring loop now also unmutes the sink and restores it to
  `default_volume` whenever it's found silent, without ever overriding a
  volume you've deliberately set as long as it isn't 0%.
- Added `default_volume` option (default `70`): the level restored by the
  fix above. Configurable rather than hardcoded, since a safe volume
  varies a lot by speaker.
- Adopted `set -euo pipefail` in `run.sh` (suggested by a reader on the
  official HA forum): catches more failure modes than `set -e` alone.
  Verified bashio's own internals already run under the same strict mode.

## 2.1.0
- Renamed from **"Bluetooth Speaker MPD Bridge"** to **"Bluetooth Audio
  Bridge"** (slug `bluetooth_audio_bridge`, was `mpd_bluetooth_bridge`):
  the add-on is no longer MPD-only. This is a breaking change for
  existing installs: reinstall under the new slug and re-enter your
  speaker's MAC address. `description` updated to match; the GitHub repo
  URL itself was intentionally kept unchanged to preserve its existing
  stars/history.
- Added a **native `media_player` entity**, independent of MPD: the
  Bluetooth speaker is now exposed as a DLNA/UPnP renderer via
  [gmrender-resurrect](https://github.com/hzeller/gmrender-resurrect)
  (compiled from source, no Alpine package exists for it), auto-discovered
  by Home Assistant's built-in `dlna_dmr` integration over SSDP. Runs
  alongside MPD on the same PulseAudio sink; both can play at once.
  `gmediarender` is now given a `--uuid` derived from `bluetooth_mac`
  (stable per speaker, distinct across speakers): without it, every
  install advertised the same fixed default UUID, so two installs for
  two different speakers would collapse into a single `media_player`
  entity instead of two (found and fixed during real-hardware testing).
- Added `enable_mpd` option (default `true`): lets MPD be turned off
  entirely for users who only want the native `media_player` output. The
  Bluetooth connection and the native `media_player` are unaffected
  either way.
- Added `host_network: true`: required for SSDP multicast discovery of
  the native `media_player` to work, since it doesn't reliably cross
  Docker's default bridge network. Documented in the README with its own
  section, since it gives the add-on the same broad network access as
  add-ons like Tailscale or Terminal & SSH.
- Rewrote README.md / README.fr.md: new capabilities documented, a
  dedicated `host_network` disclosure section, and a Voice PE section
  scoped to what's actually possible today (scripted TTS announcements
  to the native `media_player` work; live conversational replies from a
  Voice PE device do not, that would require changes to the Voice PE's
  own firmware, tracked upstream in
  [home-assistant/discussions#689](https://github.com/orgs/home-assistant/discussions/689)).
  French README switched to the formal "vous" register.

## 2.0.1
- Fixed a real-world failure mode: after a burst of rapid Bluetooth
  disconnects/reconnects (e.g. a low-battery speaker), BlueZ could report
  the connection as stable again while PulseAudio's card profile stayed
  stuck on `off` instead of switching back to `a2dp_sink` — no audio sink
  existed, so MPD had nowhere to output sound, with no visible error on
  the Bluetooth side. The monitoring loop now also checks that the
  expected PulseAudio sink exists and forces the `a2dp_sink` profile back
  if it's missing, self-healing without requiring a manual SSH fix.

## 2.0.0
- Renamed from "MPD JBL Bridge" to **"Bluetooth Speaker MPD Bridge"** (slug
  `mpd_bluetooth_bridge`, was `mpd_jbl_bridge`) — the add-on works with any
  Bluetooth A2DP speaker, not just a JBL. This is a breaking change for
  anyone who had installed the earlier private v1: reinstall under the new
  slug and re-enter your speaker's MAC address.
- Removed all installation-specific defaults (Bluetooth MAC address).
  `bluetooth_mac` is now a required field with MAC-format validation
  (`match(...)` schema) instead of shipping with a real address as default.
- Added `speaker_name` option (cosmetic label shown in MPD for the output).
- Added `reconnect_interval` option (10–300s, default 30s) to control how
  often the add-on checks the Bluetooth connection.
- Added multi-architecture support (`aarch64`, `amd64`, `armv7`, `armhf`,
  `i386`) via `build.yaml`. Primarily developed and tested on a Raspberry
  Pi 4 (aarch64); other architectures use the same mechanism but haven't
  all been verified in real conditions — feedback welcome.
- Added English + French README, MIT license, this changelog.

## 1.0.0
- Initial working version (private, single installation): MPD server
  bridging Music Assistant to a JBL Flip 3 Bluetooth speaker via a
  Raspberry Pi 4's shared PulseAudio server and Bluetooth adapter.
- Fixed during development: base image tag (`3.19` doesn't exist, use
  `3.18`), missing `bluetoothctl` (wrong package, `bluez` not
  `bluez-deprecated`), MPD startup crash from an unused local music
  database, MPD player unreachable from Music Assistant when addressed by
  the host's external IP (Docker hairpin NAT — use the internal add-on
  hostname instead), and the actual root cause of persistent playback
  failure: the config template used `{{VAR}}` (Jinja/Mustache-style)
  placeholders instead of `${VAR}`, which `envsubst` doesn't expand.
