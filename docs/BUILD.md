# Building and testing on the PC

Everything here runs on the PC. Nothing touches the car, and the game data is only ever mounted read-only.

## What you need

- Linux with Docker. On Windows that is WSL2 with Docker Engine inside the distro; Docker Desktop is not needed.
- Node.js and Python 3 on the PC, for the unit tests and the emulator. Any current version.
- Your own copy of Half-Life for the tests that run the real engine. The scripts expect the Steam folder at `/mnt/d/SteamLibrary/steamapps/common/Half-Life`; set `HL_DATA` if yours is elsewhere.

## The parts

| Folder | What it is |
|---|---|
| `port/` | This project's changes to the engine: `engine.patch` (edits to upstream files), `engine/` (new files), `pins.env` (the upstream commits). `usbpipe/` is the source of the gamepad's USB program, from nes-idrive. |
| `native/clucraft-halflife/` | The Store tool: the service and, in `bin/`, the built engine. |
| `apps/clucraft_halflife/` | The Store app: launcher, game view, status, log. |
| `kit/` | The MGU App Kit the app is built with, as plex-idrive carries it. |
| `tools/`, `test/`, `docker/` | Build, test and emulator scripts. |
| `mgu-repo.json` | What the MGU Store reads when this repository is added as a source. |

## Build the engine

```sh
bash tools/build/build.sh
bash tools/build/stage.sh
```

`build.sh`:

1. Fetches Xash3D FWGS and hlsdk-portable at the commits in `port/pins.env` into a work folder outside this repository (`~/hl-idrive`, or `HL_WORK`).
2. Lays this project's changes over the engine source.
3. Builds in an Ubuntu 18.04 container (GCC 7.5, glibc 2.27, the head unit's C library version).
4. Runs `tools/build/check-elf.sh` over the result and fails if any file could not load on the head unit.

`stage.sh` copies the result into `native/clucraft-halflife/bin/`. The Store installs a tool from files committed in the repository, so these binaries are committed. `bin/BUILD.json` records the upstream commits, the hashes of this project's engine changes and the hash of every file; `npm test` fails when `bin/` is not what those sources build.

| File in `bin/` | What it is |
|---|---|
| `clucraft-hl` | The engine's launcher, under a name of its own (the head unit's crash handler knows programs by file name). The only executable. |
| `libxash.so` | The engine, with this project's backend. |
| `filesystem_stdio.so`, `libref_soft.so`, `libmenu.so` | The engine's file system, software renderer and main menu. |
| `hl_amd64.so`, `client_amd64.so` | The game libraries from hlsdk-portable. |
| `extras.pk3` | The engine's own menu art and font. |

9.8 MB in all.

### The gamepad's program

```sh
node tools/build/build-pad.js
```

Builds `bin/clucraft-hl-pad` from `port/usbpipe/main.go` and writes `bin/PAD.json`. It needs Go 1.21 or later and nothing else, and runs on any computer, Windows included. The source is nes-idrive's `nes-usbpipe`, unchanged; with Go 1.26.5 the result is byte for byte the file nes-idrive commits, and `PAD.json` says whether it is. It has another file name here because the head unit's crash handler knows programs by file name. 1.6 MB, static.

### What the check enforces

- The launcher names the loader at `/lib/ld-linux-x86-64.so.2`, the only place the head unit has it.
- No file asks for a glibc symbol newer than 2.27.
- No file needs the system's C++ runtime; it is linked in, because the unit's is older than the container's.
- Shared libraries needed from the system are only `libc`, `libm`, `libdl`, `libpthread`, `librt` and `libasound.so.2`.

That list comes from another owner's car (see RECON.md). The probe of this car has to confirm it. On the car, the service runs the engine's self-test at every start and the Store's check fails the install if it does not pass. (It passed on the owner's car on 2026-11-20: STATUS.md.)

### Changing the engine

Edit upstream files in `<work>/xash3d-fwgs`, then run `bash tools/build/save-patch.sh` before the next build. The build resets that source to the pinned commit and applies the patch again, so unsaved edits there are lost. New files go under `port/engine/`.

## The engine backend

`port/engine/platform/mgu/`, selected with the engine option `--enable-mgu`:

- **Video** (`vid_mgu.c`): no window. The software renderer draws into a buffer, and each finished frame is converted to I420 and written to the next slot of a frame file in the format mgu-render shows (`mgvf.h`). Default size 1280x480; `-width` and `-height` change it.
- **Sound** (`snd_mgu.c`): ALSA, written for the car's sound service. It opens the device at 48 kHz (`-alsarate`), converts the engine's 44.1 kHz itself, takes whatever buffer the device has, and never waits for it. While the device takes nothing (the car has not connected it to the speakers) the sound is dropped instead of queued. The engine's own ALSA code gave up on a 48 kHz device behind a rate converter, which is what the car has.
- **Input** (`sys_mgu.c`): nothing opens a device. Keys, pad axes and touch arrive as commands on stdin (`mgu_key`, `mgu_axis`, `mgu_touch`). `mgu_pad 1` says that a gamepad is being read; the engine then applies its own Xbox button layout, once.
- **Hold** (`sys_mgu.c`): `mgu_hold 1` stops the main loop where it stands: no frame, no game time, no sound, no CPU. `mgu_hold 0` lets it go on as if no time had passed.
- **Frame rate**: capped at 30 in the backend (`-mgufps`). The engine's own cap steps aside when its vsync setting is on, which is the default.
- **Life cycle**: SIGTERM, SIGINT and SIGHUP quit the ordinary way (config saved, frame file removed, exit code 0); a second signal ends it at once. When stdin ends, the service is gone and the engine quits. It refuses to run as root.
- **Crashes**: no core dump can be written (the process is undumpable). The engine's crash report goes to the log, then the process ends within three seconds with the signal's exit code.
- **Status**: with `-mgustatus <fd>`, one line a second: state, map, frames a second, picture size, sound.
- **Self-test**: `-mguselftest` loads every library beside the program and leaves.

## Tests

| Command | What it runs | Needs |
|---|---|---|
| `npm test` | The service with a stand-in engine and a stand-in gamepad, the app's pages, `main.js` from the staged package, the manifests | Node, Python 3 |
| `bash tools/run/tests-node8.sh` | The same on Node 8, in a container | Docker |
| `bash tools/run/service.sh` | The real service with the real engine and your game data: picture, sound, input, hold, save, crash, hang | Docker, the game |
| `bash tools/run/headless.sh <name> <seconds> [args]` | The engine alone, for one picture or a timedemo | Docker, the game |
| `npm run emu` | The app in the kit's emulator, in a browser | Node, Python 3 |
| `npm run shots` | The app's pages as pictures into `docs/` | Node |

`npm run emu` fetches the kit's emulator from GitHub once, or takes a checkout you name with `--kit`. On the emulator's panel set **Manual**, speed 0 and gear P, or no game starts: with nothing known about the car, it is not parked. The emulator shows no video, so the game view there says where the picture would be.

`tools/run/service.sh` runs in a container with no network, a read-only root and the game data mounted read-only. Sound goes to a 48 kHz device with a clock and no speakers (a PulseAudio null sink), and what arrives there is recorded and checked.

## Reading a run back from the car

The app copies what the service and the engine say into its own log, which is a plain file on the head unit:

```sh
cat /var/opt/public/oap/oap_<uid>/data/clucraft_halflife.log
```

`<uid>` is the app's user; `/var/opt/mgu-deploy/state.json` names it. Lines marked `service:` are the service's (who it runs as, where the data and the saves are, the engine's check, starts, holds and ends, and every 15 seconds of a game its frame rate, CPU, memory, temperature, load and sound counters). Lines marked `engine:` are the engine's own console. The file is kept under 2 MB by the kit.

A check of the engine that did not pass leaves its reason there, from tool 0.1.1 on: `MGU selftest: no result, the engine ended with code ...` or `... was ended by SIG...`, then `engine said:` with the last things the engine wrote, then `engine check: run N gave no result, again in ...`.

## Tool 0.1.1: the engine's check (2026-11-20)

On the owner's car the launcher once showed "Engine: does not load on this head unit" with nothing behind it, until the head unit was restarted (STATUS.md). The service had run the engine's self-test once, the run had ended without a line, and the service held that against the engine for as long as it lived. Changed in the service; the engine's binaries and the app are the same:

- **Only the engine's own verdict counts as "does not load"**: a library it names as failed, a missing file, a refusal. A run that ends without a verdict (killed, cut short, no answer in 15 seconds, not started) is "not known yet": the app shows "being checked".
- **Such a run is repeated**: after 1, 3 and 8 seconds, then every 15 seconds, and at once when a game is asked for. A game starts as soon as one run passes.
- **Every failed run is logged** with its exit code or signal, how long it took and the engine's last lines. The same end again and again is logged for the first four runs, then only when it changes.
- **The Store's check** (`check.js`) waits half a minute for a verdict and, without one, fails with the last run's reason.

| Test | Result |
|---|---|
| `npm test` | 25 of 25 on Node 24 (Windows) and on Node 8.10 (container). New: a run ended by a code, by a signal and by a program that is not there; three failed runs, then a pass; a check that never gives a result |
| `tools/run/service.sh` | 41 of 41 checks, with the real engine |

Not run on the car. What ended that one run there is still not known; this version is what will say so the next time.

## Before the first run on the car (2026-11-20)

Three changes after the read-only probe of the car (RECON.md, section 10), all tested on the PC only:

- The temperature comes from the CPU's hwmon sensor when the unit has no thermal zone, as the owner's car has none.
- The run is copied into the app's log (above).
- A setting "Sound". Off, the engine opens no sound device and the app leaves the speakers alone, so a first run can be the picture alone.

The engine's binaries are unchanged.

## Phase 2 results (2026-11-19)

All on the PC. None of it has run on the car.

| Test | Result |
|---|---|
| `npm test` | 18 of 18 on Node 24 (Windows) and on Node 8.10 (container) |
| `tools/run/service.sh` | 41 of 41 checks, with the 25th-anniversary Steam data |
| App in the kit's emulator | Launcher, start, game view, "not parked" hold, return to the launcher: all seen working |

The emulator is not the car: on the owner's car only the GPU renderer's path shows a picture, and only an app's first canvas screen (RECON.md, section 4). The emulator shows more than that.

What the run with the real engine showed:

| | |
|---|---|
| Frame rate | 30.0 every second, at 1280x480 |
| Cost of a frame | 2.5 ms in the tram ride, 8% of one core, on a Ryzen 7 9800X3D |
| Memory | 97 MB in `c0a0` |
| Sound | Recorded at 48 kHz without a gap in 12 seconds of the tram ride; silent during a hold |
| Hold | No frames and 0.0% CPU over 75 seconds, then the game goes on in the same map |
| Stop | The game is saved, the engine quits with code 0, the frame file is gone; "Continue" loads the save |
| The app goes away | The game is saved and ended after the set time |
| Crash (SIGSEGV) | Exit code 139 within seconds, no core file, no frame file, the report in the log |
| Hang (SIGSTOP) | Ended by the service, with SIGKILL as the last step |
| Gamepad (a stand-in for the pad's USB packets, the real engine) | The engine applies its Xbox layout; the right stick turns, the left stick walks; Menu opens the game's menu and B closes it; D-pad and A start a new game from the game's own menu |
| Gamepad's USB program | Runs in the container; byte for byte nes-idrive's file |
| What the engine wrote | 0.1 MB: config, one save, an id file. Not counted in that: the engine's font cache (`valve/.fontcache`), which was 4.3 MB on the car |

The head unit's Atom is several times slower per core than the PC. 2.5 ms a frame here says the software renderer has room at 30 frames a second, not that the car reaches it. That is Phase 3's to measure.

## Phase 1 results (2026-11-19)

| Test | Result |
|---|---|
| Main menu | Draws, with the anniversary background and animated title. Fonts come from the engine's own pack. |
| `c0a0` (tram ride) and `c1a0` (first chapter) | Load and draw. The software-renderer crash reported upstream (issue 2666) did not occur. |
| HUD with the anniversary sprites | Draws (health, armour, ammo, flashlight). |
| Writes | Only under the writable base folder. Nothing in the game data, nothing elsewhere. |
| No sound device, no network | The engine reports it and carries on. |

### Timedemo baseline

A 38-second demo of the `c0a0` tram ride (3,763 frames), played back as fast as possible. Software renderer, one thread, including the conversion to I420 and the writes to the frame file.

| Size | Seconds | Frames a second |
|---|---|---|
| 1280x480 | 10.25 | 367 |
| 960x360 | 8.24 | 456 |
| 640x240 | 6.64 | 567 |

Measured on an AMD Ryzen 7 9800X3D, before the Phase 2 changes. To repeat it:

```sh
export HL_BASE=~/hl-idrive/run/shared
HL_STDIN="sleep 12;record tram;sleep 40;stop;sleep 2" bash tools/run/headless.sh record 60 +map c0a0
bash tools/run/headless.sh timedemo 240 -timedemo tram
```
