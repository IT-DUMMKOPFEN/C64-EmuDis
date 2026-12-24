# C64-EmuDis changes to VICE 3.11

C64-EmuDis is a modified version of VICE 3.11 (GPL-2.0-or-later). As required by the GPL, this file
lists all files that were changed or added and why. All changes: 2026-10-24 to 2026-12-24, IT-Dummkopfen.

C64-EmuDis 1.0 (2026-12-24) moved from VICE 3.10 to VICE 3.11: all changes below were carried over
onto the VICE 3.11 sources (`src/monitor/mon_lex.c`/`mon_parse.c` are generated again by flex/bison
from the VICE 3.11 grammar).

## New files
| File | Purpose |
|------|---------|
| `src/emudis_version.h` | product name, version, author |
| `src/arch/gtk3/emudis.h`, `emudis_common.c` | shared helpers (memory access, VIC-II state, colours, dialogs, heuristics) |
| `src/arch/gtk3/emudis_memview.c` | live memory viewer |
| `src/arch/gtk3/emudis_fontsearch.c` | font finder |
| `src/arch/gtk3/emudis_spritesearch.c` | sprite finder |
| `src/arch/gtk3/emudis_sidsearch.c` | SID finder / PSID export / live SID registers |
| `src/arch/gtk3/emudis_6502.c/.h` | 6502 opcode table, two-pass assembler, disassembler |
| `src/arch/gtk3/emudis_asmwin.c` | assembler window |
| `src/arch/gtk3/emudis_disasmwin.c` | disassembler window with live CPU view |
| `src/arch/gtk3/emudis_snapshots.c` | snapshot manager (10 slots with thumbnails) |
| `src/arch/gtk3/emudis_video.c` | MP4 video recorder dialog |
| `src/arch/gtk3/emudis_pages.c` | Help, History and About pages |
| `src/arch/gtk3/actions-emudis.c/.h` | UI actions for the Tools menu |
| `src/viciisc/vicii-emudis-overlay.c/.h`, `src/emudis_hooks.h` | "Sprites on screen" overlay (red frames around all sprites) |
| `data/common/vice-x64_*.png`, `data/common/vice-x64_1024.svg`, `src/arch/gtk3/Resources/VICE.icns` | new C64-EmuDis application icon (source: `packaging/icon/`) |
| `src/arch/gtk3/emudis_fullmem.c` | Full memory view: all 64KB, changes, speed 1-100 %, zoom, trainer search |
| `src/arch/gtk3/emudis_autowarp.c` | "Warp while loading": warp while a drive is busy (LED + head movement) or the tape moves |
| `src/arch/gtk3/emudis_manual.c`, `packaging/make-manual.sh` | VICE manual as one HTML file in the packages, opened by *Help → Browse VICE manual* (else the online manual) |
| `src/arch/gtk3/emudis_selftest.c`, `packaging/test/` | self test (video recording + autostart), run by the CI builds |
| `src/arch/gtk3/software_renderer.c/.h` | Cairo software renderer (no GPU needed), resource `EmuDisRenderer`, options `-softrender`/`-gpurender`, choice saved in `renderer.txt` |
| `data/hotkeys/hotkeys-emudis.vhk` | default hotkeys for the tools |
| `packaging/*` | distribution scripts (Linux, Windows, macOS; Windows/macOS based on VICE's bindist scripts) |
| `android/`, `packaging/android/build-native.sh`, `.github/workflows/android.yml` | Android app: VICE x64sc with the SDL2 UI plus touch keyboard overlay, touch joystick (port 1/2) and buttons |
| `src/c64/c64turbo.c/.h` | CPU turbo 2 - 77 MHz (Ultimate 64 style, real MHz for PAL and NTSC): on/off switch, paused while the serial bus, a drive head or the tape is busy |
| `src/arch/sdl/emudis_sdl.c/.h` | SDL UI: C64-EmuDis hooks and the Android JNI bridge (touch controls as SDL user events) |
| `.github/workflows/build.yml` | CI builds for all three platforms |

## Changed VICE files
| File | Change |
|------|--------|
| `src/arch/gtk3/uimachinemenu.c` | new **Tools** menu, C64-EmuDis entries in the Help menu |
| `src/arch/gtk3/ui.c`, `actions-joystick.c` | window title "C64-EmuDis 0.5b", register the new actions |
| `src/arch/gtk3/actions-help.c` | *Browse VICE manual* opens the bundled HTML manual or the online manual (the PDF is not built) |
| `src/arch/gtk3/uistatusbar.c` | drive LED / head / tape counter states for "warp while loading" |
| `src/arch/gtk3/uimon.c` | monitor window title |
| `src/arch/gtk3/widgets/ffmpegwidget.c` | "video scale" option (1x-4x) in the media recording dialog |
| `src/arch/shared/uiactions.c/.h` | new action IDs `emudis-*` |
| `src/arch/shared/archdep_get_vice_datadir.c` | Android: data directory from `EMUDIS_DATADIR` (set by the app) |
| `src/arch/sdl/ui.c`, `src/arch/sdl/Makefile.am` | SDL UI: handle the Android touch control events |
| `src/arch/shared/archdep_exit.c` | Android: end with `_exit()` (exit() crashed the Android UI threads) |
| `src/c64/c64cpusc.c` | CPU turbo: a fixed point accumulator decides which CPU cycles are system cycles (`CLK_INC`) |
| `src/vsync.c`, `src/emudis_hooks.h` | hook for the CPU turbo state (status bar) |
| `src/arch/gtk3/uistatusbar.c` | status bar: CPU turbo display (click to switch it on/off) |
| `src/c64/c64cia2.c` | CPU turbo: pause it at once when the serial bus lines change |
| `src/c64/c64.c`, `src/c64/Makefile.am` | CPU turbo resources, command line, per-frame check |
| `src/datasette/datasette.c/.h` | `datasette_emudis_is_playing()` for the CPU turbo |
| `src/arch/headless/ui.c` | C64-EmuDis hooks for the headless UI (used for tests) |
| `src/arch/sdl/x64sc_ui.c` | Android/SDL menu "CPU turbo (C64-EmuDis)" |
| `src/screenshot.c/.h` | `screenshot_save_no_border()`: only the 320x200 graphics area (VIC-II) |
| `src/machine.c`, `src/vsync.c` | `emudis_reset_count`: warp while loading ignores the 1541 initialising after a start or reset |
| `src/arch/shared/archdep_serial_control_list.c` | Android: no serial port list (`glob()` needs API 28, the app targets API 24) |
| `src/log.c` | log without colours to stdout also when the log file could not be opened (crash) |
| `src/arch/sdl/uimenu.c/.h`, `src/arch/sdl/uimon.c` | Android: the keyboard stays open while the monitor is open (it was hidden and shown again for every key); the C64 keyboard overlay types into the menu and the monitor |
| `src/monitor/monitor.c`, `mon_command.c` | Android: monitor command `quit` (q) leaves the monitor like `exit` instead of ending the app |
| `src/arch/shared/archdep_user_*_path.c`, `archdep_default_sysfile_pathlist.c` | own settings/data folder `c64-emudis` (does not touch an installed VICE) |
| `src/arch/shared/coproc.c` | Windows: quote the whole command for `cmd.exe /C` so paths with spaces work; let the child inherit the pipe handles (ffmpeg was reported as "not found"); keep the process handle so ffmpeg can be terminated; start the child without a console window (it took the keyboard focus while recording) and let it inherit only its pipe handles |
| `src/arch/shared/macOS-launcher.sh` | `C64-EmuDis.app` starts x64sc |
| `src/arch/shared/archdep_is_macos_bindist.c` | detect any `*.app` bundle, not only `VICE.app` (ROMs were not found in `C64-EmuDis.app`) |
| `src/arch/shared/macOS-launcher.c` | missing `<mach-o/dyld.h>` include (build error with newer Xcode) |
| `src/drive/drive-resources.c` | (true drive emulation stays on, as in VICE) |
| `src/traps.c` | kernal traps on by default for the datasette and drives 8-11 (with true drive emulation switched off there was no drive at all: "?DEVICE NOT PRESENT") |
| `src/autostart.c`, `src/autostart-prg.h` | no random autostart delay, PRGs injected into RAM by default |
| `src/gfxoutputdrv/ffmpegexedrv.c` | resource `FFMPEGVideoScale` (nearest neighbour 1x-4x), `-pix_fmt yuv420p`, prefer an ffmpeg next to the emulator, quoted output file name, wait up to 5 s for ffmpeg, robust ffmpeg detection, fixes for recording without audio (crash and dropped frames), frames before ffmpeg is connected are skipped, audio and video are sent by two writer threads with queues (the emulator never waits for ffmpeg; this fixes the freeze with ffmpeg 7/8 after an autostart during a recording), H.264 is encoded with `-preset veryfast -tune zerolatency` (real time on slower machines), a stalled ffmpeg stops the recording instead of freezing the emulator, ffmpeg messages are written to `ffmpeg.log` in the user state folder; no `-thread_queue_size` (newer ffmpeg versions refused to start with it) |
| `src/gfxoutput.h` | maximum video bitrate raised to 50 Mbit/s (for 4x videos) |
| `src/arch/gtk3/uimachinewindow.c` | renderer selection: probe Direct3D on Windows, use the software renderer if it fails or when selected |
| `src/arch/gtk3/directx_renderer_impl.cc/.h`, `directx_renderer.c` | WARP fallback, retry without feature level 11.1, HRESULTs in the log, `vice_directx_impl_probe()`, dialog offering the software renderer when DirectX fails |
| `src/arch/shared/sounddrv/soundcoreaudio.c` | macOS: reopen the sound device when the audio device changes or stops playing (e.g. Bluetooth headset connected) instead of freezing the emulation |
| `src/socket.c`, `src/vicesocket.h` | `vice_network_send_all()`: complete sends with a timeout |
| `src/viciisc/vicii-draw-cycle.c`, `src/viciisc/vicii.c` | record sprite start/width per raster line for the overlay |
| `src/raster/raster-canvas.c/.h` | hook for overlays before a finished frame is shown |
| `src/sound.c` | keep a running recording when only the playback device is reopened (a second ffmpeg was started, which froze the emulator on macOS when recording and autostarting a PRG); never wait forever for a sound device that takes no data |
| `src/sound.h` | macOS: default sound fragment size "large" (no stalls when the audio device changes) |
| `src/mainlock.c/.h` | `mainlock_get_depth()` so tool windows know whether they hold the VICE lock |
| `src/Makefile.am`, `src/arch/gtk3/Makefile.am`, `data/hotkeys/Makefile.am` (+ generated `.in`) | new files |
| `data/hotkeys/hotkeys.vhk` | include `hotkeys-emudis.vhk` |
