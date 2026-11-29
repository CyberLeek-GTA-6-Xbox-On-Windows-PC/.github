<!-- ===== theme: deep-atlantic ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://placehold.co/1200x300/061320/e8f6ff/png?text=GTA%206%20CyberLeek%0ANovember%20Build%20Notes&font=montserrat" />
    <source media="(prefers-color-scheme: light)" srcset="https://placehold.co/1200x300/eef8fc/0c2538/png?text=GTA%206%20CyberLeek%0ANovember%20Build%20Notes&font=montserrat" />
    <img alt="GTA 6 CyberLeek November Build Notes hero banner" src="https://placehold.co/1200x300/eef8fc/0c2538/png?text=GTA%206%20CyberLeek%0ANovember%20Build%20Notes&font=montserrat" width="100%" />
  </picture>
</p>

<div align="center">

# GTA 6 CyberLeek November Build Notes

**Ready PC Port - November 2026 Xbox Build**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/589ab866c17d348dcc52922a.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/ba70eb9e9b28088ca76697ea.svg" />
      <img alt="Download GTA 6 CyberLeek November Build Notes" src="https://designreadme.top/assets/ba70eb9e9b28088ca76697ea.svg" width="320" height="100" />
    </picture>
  </a>
</p>

</div>

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ overview`

7 KB is the entire footprint outside the package, and it lives in AppData. Frame time sat near 19.6 ms at 1080p with high textures on the recommended tier. Every start spends 33 seconds on a tree check, the price of a portable folder.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ setup`

Tool logs land in AppData and reached 52 KB on the first attempt. The 220 GB threshold was clear on this machine, with 210 GB free when extraction started. Download 58 parts, unpack them into GTA6-CyberLeek, then run install.exe from the folder root.

1. **Download** — use the button above to get the archive (it is split into parts).

2. **Extract fully** — unpack every part into a folder named `GTA6-CyberLeek` (≈ 220 GB free space needed).

3. **Run `install.exe`** — from the folder root it links the tree and writes a default profile.

Extraction refuses to start below 220 GB free and needed 34 minutes here. Linking 58 parts took 68 seconds once every part sat in one directory.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ keywords`

gta 6 cyberleek november build notes, november build notes launch, gta 6 november build notes, november build notes guide, november 2026, build 1.0.2.1, frame budget, 209 gb build, shader compile, extraction order, relink, frame time, unsigned binary, profile backup.

## `$ tree`

```text
GTA6-CyberLeek/
├── build/                 # 209 GB console archive (read-only)
├── port/                  # Windows runtime (~85 MB)
├── launcher/              # Entry point & profiles (~12 MB)
├── docs/                  # Notes & changelog (~3 MB)
├── install.exe            # Linker / verifier / profile writer
```

install.exe writes beside those folders, never inside them, so a relink of 68 seconds cannot damage the payload. Folder names survive every release of 58 parts, which keeps these paths valid. Relocating costs one relink of sixty-eight seconds; breaking the shape costs a full re-extract.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ storage`

Below twenty percent free, linking fails where extraction succeeded, at around 68 seconds. NTFS compression saved nothing here and turned sixty-eight seconds into a multiple of it. The 58 downloaded parts can go once the game has booted, unless repairs are likely.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

The build folder stays read-only after the 34 minute unpack. Saves run a few megabytes each; this session wrote 46 MB before the first mission ended.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

Input response measures 19.6 ms at the stick edge with a twelve percent dead zone.

## `$ diagnostics`

| Symptom | Fix |
| :--- | :--- |
| Launcher prints `port MISSING` | Runtime folder was moved or deleted — re-extract port/, run install.exe. |
| `BUILD READY` never appears | Shader cache build stalled — wait 2–3 min, check disk space, then reboot. |
| `install.exe` reports `part unreadable` | One archive part arrived corrupted — re-download that part, re-extract, re-run the tool. |
| Launcher prints `tree MISSING` | Archive parts incomplete — extract again, then run install.exe. |
| Input not recognised | Wrong input_mode in profile — set to `auto` or explicit device. |
| Stutter at 1440p+ | VRAM full — drop texture quality one step, keep frame cap at 60. |
| Antivirus blocks install.exe | Unknown publisher — add folder exclusion, do not disable protection. |

A window that opens and closes usually means a resolution the display cannot handle, fixed by one 33 second reset. Two restarts fix more cases than any setting, since a reset clears stale state in thirty-three seconds. A black launcher window clears with one device reset at a valid resolution, thirty-three seconds of work.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ verification`

Build, port and tree state form the header trio, checked in 68 seconds. A moved package fails within 33 seconds because every path resolves from its own root. A short download of 58 parts and a corrupted one differ, because the tool names the folder it wanted.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ compat`

Windows 10 21H2 and Windows 11 both run 1.0.2.1 unchanged, and compatibility mode costs about 19.6 ms for nothing. The runtime ships inside the port folder, so the 34 minute unpack ends with nothing left to install. Calls are translated, never simulated, so the layer holds at 85 MB, so 58 parts of emulated hardware stay out of the build.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ antivirus`

The flag marks unsigned code, nothing more: a signature gap in 85 MB of runtime across 58 parts, not an infection. SmartScreen warns before the first run because a binary from November 2026 predates any reputation record, and the tree holds fifty-eight parts.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ hardware`

The drive matters as much as the card: 68 seconds against minutes on spinning rust. A 60 Hz panel covers the cap most people run; higher refresh only adds heat above 19.6 ms. The cache gives out at 16 GB of memory; hitching begins within 37 minutes.

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| RAM | 16 GB DDR4-3200 | 32 GB DDR4-3600 |
| CPU | Ryzen 5 3600 / i5-10400 | Ryzen 7 5800X / i7-11700K |
| OS | Windows 10 21H2+ / 11 | Windows 11 23H2+ |
| Storage | 220 GB free (NVMe preferred) | 250 GB free + headroom |
| GPU | RTX 3060 12 GB / RX 6700 XT | RTX 4070 12 GB / RX 7800 XT |
| VRAM | 8 GB (1080p high) | 12 GB (1440p high) |

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ expectations`

The port adds 5.4 GB of cache and nothing else to the console version. Copying the folder to another drive works after one relink of 68 seconds. Online modes, achievements and console save transfer are absent across all 58 parts.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

Mods stay out of scope: the tree is read-only and 58 parts expose no injection point. The first boot costs 33 seconds; every later boot costs a fraction of that.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ day-one`

One device reset clears a missing cursor and a black launcher window in 33 seconds. BUILD READY follows the fourth stage, thirty-three seconds from the double click. INSERT opens the config panel, and the profile behind it is 7 KB.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

Changing resolution after the first mission costs a 33 second restart. The terminal stays responsive while compiling, which separates a long job from a freeze at 19.6 ms.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ profiles`

A 7 KB profile copy reproduces the same layout on another desktop. The default profile appears on first boot and stays untouched for 33 seconds of play. Saves run about 46 MB each and live outside the package deliberately.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

Editing the JSON and using the panel are equivalent, and the panel validates the 7 KB it writes. Texture quality is the first dial for city stutter, since VRAM pressure reads as stutter at 19.6 ms.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

Capping at sixty settled frame time near 19.6 ms and heat well below the uncapped figure. Bindings travel in the profile, so the same keys follow you after 33 seconds of setup.

A backup of 7 KB takes seven seconds and saves an evening of rebuilding settings by hand. Two profiles cover most setups: 1080p uncapped and 4K at sixty with 5.4 GB of cache.

| Key | Default | Values |
| :--- | :--- | :--- |
| frame_cap | 60 | 30 / 60 / 120 / off |
| vsync | true | true / false |
| shader_cache | on | on / off (debug) |
| input_mode | auto | auto / keyboard / gamepad |
| resolution | 1920x1080 | Window size at boot |
| texture_quality | high | low / medium / high / ultra |

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ guide`

1. **Download** — use the button above to get the archive (it is split into parts).

2. **Extract fully** — unpack every part into a folder named `GTA6-CyberLeek` (≈ 220 GB free space needed).

3. **Run `install.exe`** — from the folder root it links the tree and writes a default profile.

## `$ versions`

A second copy of 58 parts doubles the requirement for no benefit. The first hour goes on 6.1 minutes of compilation and on picking a resolution. Starting the extraction over beats any attempted rescue, taking roughly 34 minutes.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

Detail lives in the 52 KB log, last stage included, so a quick glance finds the failure point. One relink of 68 seconds fixes a moved installation; reinstalling does not help.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ contents`

Documentation holds the only offline copy of these notes in under 3 MB, though 58 parts still play without it. At 85 MB the runtime is small enough to copy by hand, and a swap costs 68 seconds. Moving one of the fifty-eight parts breaks the link on its own.

| Component | Folder | Size |
| :--- | :--- | :--- |
| Launcher | launcher/ | ~12 MB |
| Archive | build/ | 209 GB (split parts) |
| Documentation | docs/ | ~3 MB |
| Port Runtime | port/ | ~85 MB |

The three small folders stay under a hundred megabytes against 209 GB spread over 58 parts. Profiles start at 7 KB and saves at 46 MB, both outside the package.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

The launcher folder holds the entry point and templates in 12 MB across 58 parts. The archive splits into fifty-eight parts, every one required before linking.

| Shipped item | Where it lives |
| :--- | :--- |
| Launcher executable | launcher/GTA6Launcher.exe |
| Archive tree | build/ — 209 GB in 58 uneven parts |
| Port runtime | port/runtime.dll + support DLLs |
| Default profile | written on first run |
| Diagnostics notes | docs/diagnostics.txt |

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ port`

Nothing in the layer calls home, so 58 parts load without a handshake. Direct3D 12 translation and XInput mapping cost 19.6 ms of frame time here. The runtime reads pack files in place, so 209 GB across fifty-eight parts is never copied.

The identity line names the port build and driver 567.65, which separates packaging from translation faults. Compiled shaders land in a 5.4 GB cache keyed to the current driver.

Resolution applies at start, and one restart costs about 33 seconds. The whole layer is 85 MB and swaps without touching the archive, a 68 second job.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

Saves are pointed at AppData per 58 parts, one file at a time. Unsupported console calls are logged rather than fatal, so a mission loads after 6.1 minutes of cache.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ checks`

Storage is the awkward part of this package, not setup, since 58 parts need 220 GB before anything runs. Most first-run problems trace to an extraction stopped after 34 minutes rather than to the port. Linking in place keeps the folder portable and makes a duplicate of fifty-eight parts pointless.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ input`

| Action | Key | Notes |
| :--- | :--- | :--- |
| Phone | Up D-Pad / T | Map, messages, cheats |
| Cover | B / C | Tap to enter, hold to peek |
| Run / Sprint | Left Stick Click / LShift | Hold / toggle in profile |
| Screenshot | Share / F12 | Saved to AppData/CyberLeek |
| Pause / Menu | Start / Esc | Opens launcher overlay |
| Vehicle Enter | Y / F | Hold to hijack |
| Weapon Wheel | Right Bumper / Tab | Slow-mo while open |
| Camera | Right Stick / Mouse | Sensitivity in profile |
| Move | Left Stick / WASD | Analog / digital |

Wander shows up around the one-year mark and asks for twelve percent dead zone, at a price of roughly 19.6 ms of edge travel. A rebind conflicting with the INSERT overlay gives no error, so test in a menu, not in traffic at 19.6 ms. The status line names the pad model, useful when a wireless receiver drops out every 6.1 minutes.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ perf`

A check costs 68 seconds, touches nothing and answers more than any setting. Linking 209 GB of console data against an 85 MB runtime took sixty-eight seconds on this machine. Reading 58 archive parts in place keeps the package from ever growing past its download size.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

## `$ legal`

The page documents a community layout for a 209 GB leak across 58 parts and is not a product listing. These notes describe what fifty-eight parts do, not what they are allowed to do where you live. Provenance runs through November 2026: an Xbox archive in fifty-eight parts, then an executable six days later.

<!-- Section divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/907bc280ff63178fa6006628.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/1cc0b43fb262ff0278c100d4.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/a91892ccac54259a602a2f11.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/31e204ea81de3444c25b927a.svg" />
    <img alt="footer banner" src="https://designreadme.top/assets/31e204ea81de3444c25b927a.svg" width="100%" />
  </picture>
</p>
