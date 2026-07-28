# EloFight desktop (beta)

Unsigned builds from [github.com/elofight/releases](https://github.com/elofight/releases/releases).  
**Not notarized / not Authenticode-signed.** OS security warnings are expected until we ship signed builds.

## Download

1. Open **[Releases](https://github.com/elofight/releases/releases)**.
2. Pick the latest tag (e.g. `v0.1.0`).
3. Download the archive for your OS:

| OS | File |
|----|------|
| macOS (Apple Silicon) | `elofight-macos-aarch64.tar.gz` |
| Linux x86_64 | `elofight-linux-x86_64.tar.gz` |
| Windows x86_64 | `elofight-windows-x86_64.zip` |

## Install layout

Extract anywhere. Suggested:

```text
EloFight/
  elofight          # or elofight.exe on Windows
  README-DESKTOP.md
  roms/             # create this; drop your ROMs here
    kof98/
    sf2ce/
```

ROMs are **not** included. Place game files under `roms/<game_id>/` the same way as the web client upload layout.

## Run — macOS (unsigned)

Gatekeeper will block double-click the first time.

**Option A — Right-click (GUI)**  
1. Right-click `elofight` → **Open**.  
2. Confirm **Open** in the dialog.

**Option B — Clear quarantine (Terminal)**

```bash
cd /path/to/EloFight
xattr -dr com.apple.quarantine ./elofight
chmod +x ./elofight
./elofight
```

If macOS still refuses: **System Settings → Privacy & Security** → allow the blocked app.

## Run — Linux

```bash
cd /path/to/EloFight
chmod +x ./elofight
./elofight
```

You may need OpenGL drivers and ALSA/PipeWire. On Debian/Ubuntu-like systems, if the binary fails to start with missing libraries, install common desktop/audio packages for your distro.

## Run — Windows

1. Extract the zip.  
2. Double-click `elofight.exe`.  
3. If **SmartScreen** appears: **More info** → **Run anyway**.

## Config

Release builds bake production Nakama settings at compile time.  
Optional overrides: place a `.env` next to the executable (same keys as [`.env.example`](../.env.example) in the private client tree).

Do **not** enable `ELOFIGHT_INSECURE_TLS` in normal use; that is for broken local trust stores only.

## Support

- Web play: https://elofight.com  
- Engine source: https://github.com/elofight/emufight  
- Release issues: open an issue on https://github.com/elofight/releases  
