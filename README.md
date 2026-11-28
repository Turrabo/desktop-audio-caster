# Desktop Audio Streamer

Casts whole-device Windows audio to Google Nest / Chromecast speakers and
speaker groups, from a tray icon.

Built to replace SamDel's ChromeCast-Desktop-Audio-Streamer after it proved
unreliable (flaky connects, latency drifting to 10 s). Design + rationale:
[docs/plan.md](docs/plan.md).

## Install

1. Download **DesktopAudioStreamer.exe** from the
   [latest release](https://github.com/Turrabo/desktop-audio-caster/releases/latest).
2. Run it. A cast icon appears in the system tray (near the clock). No Python
   or setup needed.

Windows SmartScreen may warn on first run because the exe is unsigned — choose
**More info → Run anyway**. Casting needs the speakers on the same LAN.

On first launch the app asks for administrator approval once (a Windows
`netsh` prompt) to register its firewall rule. Speakers fetch the audio over
the network, and Windows scopes its own firewall prompt to whichever network
profile happens to be active — flip between Private and Public later and
casting silently breaks. The app's rule covers every profile but only accepts
connections from your local subnet. If you decline the approval, allow the
app for **both** private and public networks when Windows asks on the first
cast; otherwise casting stops with a firewall error explaining the fix.

## Updates

The app checks GitHub for a newer release a minute after it starts and then
once a day. When there is one, the tray icon says so and its right-click menu
gains **Update to vX.Y.Z**. Choosing it (while nothing is casting) downloads
the new exe next to the current one, checks it against the size and SHA-256
GitHub publishes, swaps it in and restarts the app - same location, so
Start with Windows and the firewall rule keep working. If anything goes wrong
the current version keeps running. Runs from source never self-update.

## Use

Left-click the tray icon for a popover listing your speaker **Groups** and
**Speakers**. Click a device's play button to start casting; the button spins
while it connects, then becomes a stop button. Each device has a volume slider
(mouse-wheel over it nudges ±2%). The header shows live status — grey idle,
amber connecting, blue casting, red error. Toggle **Start with Windows** and
**Exit** at the bottom. Launching the app again just re-opens the popover.

The gear in the header opens **Settings**:

- **Latency** — a slider (with Low / Balanced / Safe presets) for the mirror
  path's target delay. Changing it re-negotiates a live cast on the fly.
- **Play on** — where audio is audible while casting: *Speakers only* (this PC
  muted, the default), *This PC only* (speakers silent), *Both*, or *Auto*
  (your PC's own mute switches between them — mute the PC to send audio to the
  room, unmute to keep it at your desk).

Config + logs live in `%APPDATA%\desktop-audio-streamer\`.

## How it works

Two cast paths, chosen automatically per speaker (`cast_mode` in config:
`auto` by default, or force `mirror` / `http`):

- **Mirror (default when possible)** — the same low-latency Cast protocol
  Chrome uses for tab casting: Opus audio over encrypted RTP, negotiated
  directly with the speaker. The receiver honours the requested playout delay
  exactly (the in-app latency slider), and the sender chain adds only ~25 ms,
  so a solo speaker measures ~100 ms end-to-end at a 50 ms setting (measured
  with an AV-sync tester). Speaker groups add a further ~0.6 s: Cast's own
  multi-room sync buffer, outside the protocol's control, so a group measures
  ~0.7 s regardless of the slider. The slider still sets how long the speaker
  waits for a late or re-sent packet before skipping it, so for groups a high
  setting is free insurance against dropouts. While casting, the log records
  NACKs, retransmits and unrecoverable losses once a minute; all zeros means
  the setting is riding a clean link. Needs 48 kHz stereo capture (the usual
  Windows default); anything else uses the HTTP path.
- **HTTP (automatic fallback)** — battle-tested
  [pychromecast](https://github.com/home-assistant-libs/pychromecast) plus
  lossless PCM WAV over the LAN to the Default Media Receiver. The receiver
  pre-buffers ~9 s of live WAV; one watchdog auto-trims that by seeking to the
  live edge, landing at ~1.1 s end-to-end (~1.3 s for groups), measured, and
  re-trims if lag creeps past 2 s.

Both share one single-clock pacer (fixed, drift-free latency), a resident
discovery browser, and a watchdog. If a mirror session can't start or drops,
the app falls back to the HTTP path automatically, so casting keeps working
even though mirroring rides an undocumented protocol Google could change; set
`cast_mode` to `http` to pin the stable path. Audio via a bundled
[libopus](https://opus-codec.org/); encryption via Windows' own crypto (no
extra dependencies). See [docs/mirror.md](docs/mirror.md).

## How audio is captured

Two capture backends, chosen automatically at cast start:

- **Process loopback (default on Windows 10 build 20348+)** — captures the whole
  system mix *before* the endpoint volume/mute stage, so the cast is decoupled
  from the PC: muting or turning down the PC leaves the cast at full strength.
  Always 48 kHz stereo, and not tied to a render device (a default-device switch
  doesn't break it). A one-off trial activation at startup decides availability;
  anything older or a failed activation falls back to the next path.
- **Endpoint loopback (fallback)** — WASAPI loopback off the render endpoint, at
  the device's native rate. On this machine's driver the endpoint volume scales
  the captured signal (volume 0 = dead capture), so this path pins the endpoint
  volume to 100% while casting and the cast loudness in *Both* / *Auto* follows
  the PC volume.

## Silent-machine behaviour

By default (output mode *Speakers only*) the local output endpoint is muted
while casting, so only the speakers make sound, and the app re-asserts that mute
while the cast runs (a stray mute-key press won't un-silence the room). On the
process-loopback path that's all it does — the cast is decoupled, so your PC
volume is left alone. On the endpoint-loopback fallback it also pins the volume
to 100% (the capture would otherwise be scaled by it). A marker file restores
the endpoint if the app dies without cleanup. The other output modes leave the
PC audible and instead feed silence to the cast when the speakers should be
quiet, so no device volume is ever written for muting.

## Volume safety

All speaker-volume writes go through one choke point, `streamer/safety.py`, whose
rules are config-driven (`max_volume`, `office_names`, `allow_group_volume`).
Shipped defaults are fully permissive. `tests/test_no_rogue_volume.py` fails if any
other module gains a volume call.

## Build from source

Requires Python 3.11+ on Windows (3.14 used for the current build).

```
git clone https://github.com/Turrabo/desktop-audio-caster
cd desktop-audio-caster
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\pythonw launch_tray.pyw        # run from source
```

Rebuild the distributable exe (regenerates `dist\DesktopAudioStreamer.exe`):

```
.venv\Scripts\pip install pyinstaller
.\scripts\build.ps1
```

There's also a CLI sharing the same engine:

```
.venv\Scripts\python cli.py devices                  # list speakers/groups
.venv\Scripts\python cli.py start "Living Room"      # cast (Ctrl+C stops)
```

Run the tests with `.venv\Scripts\python -m unittest discover -s tests`.
UI design notes: [docs/ui-plan.md](docs/ui-plan.md).

## License

GPL-3.0 — see [LICENSE](LICENSE). Bundles Roboto and Material Icons Round (both
Apache-2.0); see [assets/README.md](assets/README.md).
