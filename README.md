[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-dawgog-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dawgog) https://buymeacoffee.com/dawgog

# BSMT.DSP — DOWNLOADS

<a href="https://buymeacoffee.com/dawgog"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="48"></a>

**DR.DAWGOG AUDIO TOOLS** — a free brutalist audio plugin suite for
Windows (VST3 + standalone, 64-bit) and macOS (VST3, beta). **34 plugins.**

## The suite

Every plugin shows up in your DAW with its type, e.g. **BASEMENT (Reverb)**.

| # | Plugin | What it is |
|---|--------|-----------|
| 01 | **BONESAW** | 12-band M/S parametric EQ — drag the curve, live before/after spectrum, piano-key ruler |
| 02 | **BASEMENT** | character reverb — procedural impulses, tempo-synced pre-delay + decay |
| 03 | **KNUCKLE** | compressor — VCA / FET / OPTO circuits + one-knob SMASH |
| 04 | **CEILING** | lookahead true-peak limiter + full BS.1770 LUFS metering with streaming targets |
| 05 | **OVERBITE** | oversampled clipper — DELTA "hear what dies" monitor, TP-SAFE |
| 06 | **STAIRWELL** | tape delay — tape-style glides, darkening repeats, true ping-pong, ducking |
| 07 | **PISTON** | transient shaper — differential attack/sustain, PUNCH window, clip catcher |
| 08 | **LOCKJAW** | vocal tuning — natural or full robot, KEY/SCALE, note keyboard, FIND KEY, LIVE low-latency mode |
| 09 | **XEROX** | vocal doubler — 4 detuned copies, HUMAN drift, instant width |
| 10 | **ELEVATOR** | automatic vocal rider — stop drawing volume automation |
| 11 | **LARYNX** | formant + pitch mangler — gender/size shift, ROBOT mode |
| 12 | **CROWBAR** | sidechain spectral space-maker — the beat ducks only where the vocal lives |
| 13 | **SOLVENT** | dynamic resonance suppressor — dissolves harshness only when it flares |
| 14 | **BEDROCK** | 808/sub enhancer — follows the 808's note, subs that knock on phone speakers |
| 15 | **SLINGSHOT** | ad-lib throw FX — one giant THROW pad, tempo-synced tails |
| 16 | **INTERCOM** | vocoder/harmonizer — robot stacks and in-key chord harmonies from one voice |
| 17 | **PUMPJACK** | tempo-synced pump — sidechain feel with zero routing, drawable steps |
| 18 | **DEADBOLT** | gate/expander — hysteresis + hold, never chatters |
| 19 | **WINGSPAN** | stereo imager — 2-zone width, mono-safe low end, correlation meter |
| 20 | **SEANCE** | chorus/ensemble — two to six detuned voices circling the stereo field |
| 21 | **ATTIC** | lo-fi texture — AGE macro, wobble, crackle, hiss, PHONE/RADIO/VHS boxes |
| 22 | **TRENCH** | performance filter — DJ-law cutoff, screaming resonance, tempo sweeps |
| 23 | **FURNACE** | saturator — TAPE / TUBE / IRON heat at up to 8x oversampling |
| 24 | **MUZZLE** | de-esser — level-independent sibilance control |
| 25 | **VICEGRIP** | 3-band OTT — the modern density sound on one DEPTH knob |
| 26 | **WINDPIPE** | breath control — duck breaths, or boost them for ASMR intimacy |
| 27 | **MOUTHPIECE** | one-knob vocal strip — gate, comp, de-ess, tone, heat on the MOUTH macro |
| 28 | **SLUDGE** | phase smear — turns the click of a kick or 808 into a short fall, no distortion |
| 29 | **EXIT SIGN** | one-knob transitions — takes the beat out and drops it back in, AUTO over 1/2/4/8 bars |
| 30 | **SHRAPNEL** | granular effect — flying pieces on a SIZE/WILD pad, always in key and in time |
| 31 | **INSPECTOR** | auto EQ — pulls down the mud, brings up what is hidden, zero latency |
| 32 | **LOOSE MARBLES** | bounce delay — echoes that fall and bounce like real marbles |
| 33 | **RANSOM NOTE** | slice FX — cuts the beat into pieces, every piece gets its own effect |
| 34 | **INSIDE VOICE** | word rider — levels every single word of a vocal |

## Install

### Windows

### [&#11015; DOWNLOAD — BSMT-DSP-Setup-1.3.0.exe](https://github.com/Dalailalama/bsmt-dsp-releases/releases/download/v1.3.0/BSMT-DSP-Setup-1.3.0.exe)

*(Windows 64-bit installer. That link is all you need — the "Source code"
zips GitHub adds under Releases are automatic and contain nothing but this
page.)*

1. Download the installer above.
2. **Close your DAW**, then run it. Windows SmartScreen may warn on new
   releases (unsigned indie build) — click **More info → Run anyway**.
3. Pick your plugins and the VST3 folder (default
   `C:\Program Files\Common Files\VST3`). Standalone apps are optional and
   off by default — tick STANDALONE APPS if you want them.
4. Rescan plugins in your DAW. Done.

### macOS (beta)

### [&#11015; DOWNLOAD — BSMT-DSP-mac-1.3.0.zip](https://github.com/Dalailalama/bsmt-dsp-releases/releases/download/v1.3.0/BSMT-DSP-mac-1.3.0.zip)

VST3, Apple Silicon + Intel. Unzip, double-click `INSTALL.command`, then
rescan plugins in your DAW. If macOS blocks the script the first time:
right-click → Open, or System Settings → Privacy & Security → Open Anyway.
The Mac build is a beta (unsigned, and not yet tested by us in a Mac DAW) —
tell us how it runs.

## Updating

From v1.2.0 on, every plugin shows a small **UPDATE AVAILABLE** badge when a
newer version is out (it looks once a day; nothing is downloaded or installed
by the plugin — a click opens this page). To update: close your DAW and run
the newer installer. It detects your version and updates in place. Projects
and presets are untouched.

Don't want the check? Add the line `update.check=0` to
`%APPDATA%\DRDAWGOG\BSMT.DSP\settings.ini` (macOS:
`~/Library/Application Support/DRDAWGOG/BSMT.DSP/settings.ini`).

## What's new in v1.3.0

- **7 new plugins:** INSIDE VOICE, RANSOM NOTE, LOOSE MARBLES, INSPECTOR,
  SHRAPNEL, EXIT SIGN and SLUDGE.
- **BEDROCK** follows the note of your 808 and shows where the low end peaks,
  plus EVEN, SLIDE, BLOOM, LADDER, TUNE and RANGE.
- **LOCKJAW** tunes more naturally, with a note keyboard and FIND KEY.
- **Much less CPU:** an open window that is idle or silent now uses about 1 %
  of a core instead of 4-10 % (ECO on).
- **Presets fixed:** 116 of the 188 older factory presets loaded some switches
  and lists wrong. Now they all load as designed.
- The DUST knob is gone from BASEMENT, STAIRWELL and SEANCE. Everything else in
  your saved projects loads as before.

Details on the
[release page](https://github.com/Dalailalama/bsmt-dsp-releases/releases/tag/v1.3.0).

### v1.2.0

All 27 plugins were revised from the inside: safer with every buffer size
and sample rate, no more clicks when you move or automate controls, cleaner
highs and far less aliasing, and one bad audio sample can no longer silence
a plugin. Details on the
[release page](https://github.com/Dalailalama/bsmt-dsp-releases/releases/tag/v1.2.0).

## Requirements

64-bit Windows 10/11, or macOS 10.13+ (VST3). Any VST3 host (FL Studio,
Ableton, Reaper, ...). Nothing else to install.

## Support

The suite is FREE / UNCUT. If it earns a place in your chain, fuel the
basement: **[buymeacoffee.com/dawgog](https://buymeacoffee.com/dawgog)**

---
BSMT.DSP V1.3 · DR.DAWGOG · FREE / UNCUT
