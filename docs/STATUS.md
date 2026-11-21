# Status

Last updated 2026-11-20.

- Phase 0 (recon): the car was probed on 2026-11-20, read-only ([RECON.md](RECON.md), section 10). A second read with the stick and the pad plugged in followed the same day. One read is left: the free space (`df`, waiting for the owner's OK).
- Phase 1 (PC build): finished.
- Phase 2 (backend, service, app, Store package, gamepad): finished on the PC. Details in [BUILD.md](BUILD.md).
- Phase 3 (first run on the car): done but for the ten-minute measure. Installed through the Store on 2026-11-20, the Store's check passed, and the owner played two minutes of the first chapter: picture, sound and the USB pad work, at 30 frames a second. The figures are under "The first run on the car".

On the car so far: one game of two minutes, read back from the app's log. Not yet: ten minutes, a fight, the full picture size.

## Read from the car on 2026-11-20

Read-only, with the car awake on Wi-Fi and nothing plugged into its USB ports. The full table is in RECON.md, section 10.

- **Everything the staged files need is there:** glibc 2.27 with the loader at `/lib/ld-linux-x86-64.so.2`, `libasound.so.2` with the SmartXbar plugin, Node 8.16.2, the user `nobody`, the groups `mgu_alsa` and `mgu_usb`, the CarLife route's shared memory, a CPU with every instruction the build uses (no AVX is used, and the car has none).
- **Store:** `mgu-deploy` 0.8.20 (this tool asks for 0.7.0), `mgu-render` 0.6.23, and the controller gate `mgu-inputgate` 1.1.0. plex-idrive's and nes-idrive's tools are installed the way this one will be.
- **Firmware:** BMW MGU `J18_21w31.5-1-5`, kernel `4.14.198-apl`. Atom A3960 with four cores and turbo off; 5.5 GiB RAM, 2.2 GB available. The screen runs 1920x720.
- **About one and a half of the four cores are busy with only the HMI up.**
- **No thermal zone.** The CPU's own sensor read 54 to 57 C at rest and names 110 C as its limit. The service read thermal zones only; it now reads this sensor.
- **`TasksMax` is not enforced on this car** (no `pids` controller). `CPUQuota`, `MemoryLimit` and `LimitCORE` are what limits the service here.
- **The owner's stick** (57 GB, exFAT, no volume name, with `Half-Life\valve` on it) **is mounted by the car and readable there**: at `/media/<volume serial>`, by the unit's exFAT driver, with every file readable by everyone, names matched without regard to case. So the service's user can read the game, and the service's finder will see it.
- **The stick is mounted read-only.** Saves and config therefore go to the tool's folder on the head unit (decision 3), not to the stick.
- **The pad is seen** behind the owner's hub (`045e:02ea`), and its node is open to the group `mgu_usb`, which the service's unit asks for.

## On the car after the install (2026-11-20)

The owner added the source in the Store, installed the tool and the app, and restarted the head unit. Read back afterwards with `ls`, `cat`, `grep` and `head` only:

- **What the Store wrote is what step 6 lists.** Every file of the tool with its mode, the `current` link, the two units with the Store's drop-ins, the socket enabled, `clucraft-hl` and `clucraft-hl-pad` on the crash handler's list, `clucraft-halflife` on the recovery manager's. The root file system is read-only again. The Store's state file lists tool 0.1.0 and app 0.1.0; the app got a user of its own (12240 in this install).
- **The Store's check passed** at the first start after the install (`last-verify.json`: `clucraft-halflife` 0.1.0, ok). It passes only when the service answers on its socket and the engine's self-test passes. So the engine and its libraries load on this car with every symbol resolved.
- **The socket** belongs to root and the app's own group, mode 0660. **The state folder** belongs to `nobody`.
- **At rest nothing of the project runs.** Four and a half minutes after the head unit's start, no process of the service, the engine or the app was in `/proc`. The service ends itself after a minute without a request.
- **The app had not been opened when this was read.** The car's app manager had started it twice by itself, after the install and after the restart, each time without screens, and ended it within 20 seconds. The NES app's log shows the same after each of its installs, and that app then starts with its screens when it is opened from the menu. The state folder was made in the second of these starts, so the app reached the service then.
- **Seen in that start, meaning unknown:** the renderer offered the app no controller. Whether it does when the app is opened from the menu is for step 8. Without it the knob does not reach the game; the HMI's own Back leaves the app, and that ends the game.
- **Not read:** the service's own log. It is in the journal, and `journalctl` is not on the owner's list. The app copies it into its own log once it is open.
- The SDK's errors about a user token in the app's log are in the NES app's log as well.

## The first run on the car (2026-11-20)

Right after the install was read back, the owner opened the app and loaded the game, in one go and not in the three steps planned: "it all works! Sound, controller". The app's log of that run was read from the unit afterwards with `cat`; the tool's state folder with `ls`.

| | |
|---|---|
| Game | New game, 1 min 59 s, the tram ride (maps `c0a0`, `c0a0a`, `c0a0b`). It ended from the game's own menu |
| Picture | 1280x480, the software renderer, shown through the Store's renderer |
| Frame rate | 30 in every one of the seven samples, 15 seconds apart. 30 is the cap |
| CPU, the engine alone | 40 to 54 % of one core |
| Memory, the engine | 98 to 107 MB |
| Temperature | 50 to 53 C |
| Load average | 3.3 to 4.0, on four cores |
| Sound | On, 0 underruns. The car's route came up 5 seconds after the first start |
| Pad | The service read the Xbox pad (`045e:02ea`) from the start of the game |
| Service | Ran as `nobody` with the groups `mgu_usb` and `mgu_alsa`. Engine self-test passed (Xash3D FWGS 0.21, build 4248) |
| Game data | Read from the stick (`/media/<volume serial>/Half-Life`, read-only). In the game 15 seconds after "New game" at the latest |
| Saves | On the head unit, `/var/opt/clucraft-halflife/state/base` |

What the log also shows:

- **An HMI popup covered the app three times** during the game. Each time the app took its picture down and the service held the game, as built. The log does not say what the popups were.
- **Twice the app was then opened again from the menu, and the renderer did not have it in front** for a while ("drawing in the HMI"). On this car the HMI's own picture path does not work, so the game's picture was probably missing then. Not confirmed by the owner.
- **The game was ended from its own menu, and that writes no save.** "Continue" needs the save the service makes when the app's Stop is used. The two level-change saves of the tram ride are there, but the launcher does not offer them.
- **The state folder holds 4.6 MB, not the 0.1 MB stated before.** 4.3 MB of it is the engine's font cache, written at the first start. The PC listing that gave 0.1 MB left the font cache out. Saves and settings are 0.1 MB.
- **The renderer offers this app the iDrive controller** when it is opened from the menu. Whether the knob was used in the game is not in the log.
- **At the head unit's next start** (two hours later) the app's log had no new line, so the app had not started by itself, and the frame file was gone from memory.

Not said by the owner: whether the picture looked right and smooth, which way the sticks point, how the game's menu was steered, and what the popups were.

### A later try the same day: "Engine: does not load on this head unit"

Seen on the owner's photo of the launcher, not read from the car (it was not on the Wi-Fi). Service 0.1.0, game data, saves, gamepad and "parked" were all green; the engine's row was red with no reason behind it.

- **What that row means.** The service runs the engine's self-test once when it starts. This time the test run ended without one self-test line: no "passed", no library named as failed, and not the 15-second timeout. Any of those would have been shown in place of the bare text.
- **The cause is not known.** The same files passed the test at the Store's check after the install and at the first game. Nothing the engine does before the test depends on what a game left behind (`host.c` up to `Platform_Init`), so something outside the engine ended or cut short that one run.
- **A restart of the head unit cleared it** (the owner's report: "I was able to get it working again"). That fits one failed run that the service then held on to: the service itself answered the whole time, so it had not crashed. Not read from the car.
- **Two faults of the service, whatever the cause.** A failed test is final until the service ends, and it is never tried again. And the service keeps only self-test lines, so the exit code, the signal and anything else the engine said are lost: the app's log will not hold the reason either.
- **Tool 0.1.1 mends both** (BUILD.md, "Tool 0.1.1"). A run without a verdict is "not known yet" and is run again, by itself and when a game is asked for; every failed run is logged with its exit code or signal and the engine's last lines. Tested on the PC only: 25 of 25 on Node 24 and Node 8, 41 of 41 with the real engine. **Not on the car**: 0.1.0 is installed there until the owner updates the tool in the Store.

## Works on the PC

- The engine and the game libraries build in an Ubuntu 18.04 container, pass the check against the head unit's C library, and are staged in `native/clucraft-halflife/bin`.
- The engine's backend: picture into mgu-render's frame file, sound through ALSA at 48 kHz, input and "hold" as commands from the service, a 30 frames a second cap, no core dump on a crash.
- The service with the real engine and the 25th-anniversary Steam data (`tools/run/service.sh`). New game, the game's menu, save on stop, "Continue", three picture sizes, recorded sound.
- The rules the service keeps: no game unless the app has just said "parked"; the game stands still when the car moves, when the app is not on the screen and when the app says nothing; it ends when the app goes away, after a crash and after a hang.
- **Gamepad**, with a stand-in for the pad's USB packets and the real engine: the engine applies its Xbox layout, the right stick turns the view, the left stick walks, Menu opens the game's menu and B closes it, and a new game can be started from the game's own menu with D-pad and A alone. A pad's input never reaches a game that stands still, and the engine is told "everything let go" before a hold.
- The gamepad's USB program is built from nes-idrive's source and is byte for byte nes-idrive's own file. It runs in the test container.
- The app: launcher, game view, status, log, four settings (picture size, sound, touch, the figures over the game). 22 of 22 unit tests on Node 24 and on Node 8.10, and the app runs in the kit's emulator.
- **The app's log carries the run.** The service's log lives in the head unit's memory and the engine's in the service's. The app copies both into its own log, each line once: who the service runs as, where the data and the saves are, the engine's check, and every 15 seconds of a game the frame rate, CPU, memory, temperature, load and sound counters. That log is a file on the unit which `cat` can read, so a run on the car can be read back without any command outside the owner's list.
- The Store package: `mgu-repo.json`, the tool's `component.json` and units, the app's `app.json`; checked against the Store's documented rules by the unit tests.
- **The Store's own code takes the package** (2026-11-20, on the PC, with the Store's repository at its commit of 2026-11-19): its source reader lists both components and skips none, and packs the tool; its deploy tool (0.8.26, on Node 8.10, in a made-up head-unit root as its own tests use) installs that tool with exit 0: the files with their modes, the two units and their drop-ins, the socket enabled, the names on the crash handler's and the recovery manager's lists, "starts at the next boot", "is checked at the next start". The car has deploy tool 0.8.20. Not covered by this: the app's build on the unit, and the check at the next start, which runs the real engine.

## Untested on the car

- **More than two minutes, and more than the tram ride.** Nothing is known about a fight, a large room, or ten minutes of heat.
- **The full picture size** (1920x720) and the smallest one. Only 1280x480 has run.
- **The service's limits.** The engine used half a core, so `CPUQuota` and `MemoryLimit` were never reached.
- **The iDrive controller in the game**, the long press to leave the game, and touch.
- **The parked gate when the car moves.** Both signals were subscribed and the game started, so the gate read "parked". Driving off has not been tried.
- **The app's Stop and "Continue".** The one game so far was ended from its own menu.
- **Unplugging the pad or the stick during a game.**
- **What the HMI popups do to the picture** when the app comes back (above).
- Input delay of the pad. Not measured anywhere.
- A crash or a hang of the engine on the car. The PC tests cover them; the car has seen neither.

## Phase 3, step by step

Each step waits for the owner. Steps 1 to 3 write nothing on the head unit.

| | Step | Who | Writes on the head unit | Undo |
|---|---|---|---|---|
| 1 | **Done 2026-11-20.** `valve` (4,250 files, 506 MiB) copied from the Steam folder to the stick as `Half-Life\valve`, and every file compared with the source by SHA-256: identical. The stick was empty and was not formatted. The service's own finder, pointed at it on the PC, finds the game there | Claude | Nothing | Delete the folder from the stick |
| 2 | **Done 2026-11-20.** Stick and pad into the car; one more run of `tools/probe/20-usb-snapshot.sh` and two `ls` of the stick. The stick is mounted read-only and readable by everyone; the pad is seen (RECON.md, section 10, "Second read") | Owner plugged, Claude read | Nothing | - |
| 3 | `df` once, for the free space under `/var/opt` | Claude, with the owner's OK (it is not on the ten-command list) | Nothing | - |
| 4 | **Done 2026-11-20.** The commits made up to the second read are pushed | Claude, with the owner's OK | Nothing | - |
| 5 | **Done 2026-11-20.** The repository is public, at the owner's word. `mgu-repo.json` is readable without signing in, and the repository's tarball is 8 MiB (the Store's limit is 64) | Owner's choice | Nothing | Make it private again |
| 6 | **Done 2026-11-20** by the owner, and read back: all of it is there as listed. In the Store: add the source `clucraft/halflife-idrive`, install the tool `clucraft-halflife` and the app "Half-Life" | Owner, in the car | The Store writes: the tool's files under `/var/opt/clucraft-halflife/versions/0.1.0` with a `current` link (12 MB); two units and their drop-ins in `/etc/systemd/system` (`clucraft-halflife.socket`, `.service`), the socket enabled; the names `clucraft-hl` and `clucraft-hl-pad` added to the crash handler's list (`/etc/crashhandler-restartlist.conf`) and `clucraft-halflife` to the recovery manager's (`/etc/recmgr-restartlist.conf`); the app in its own folder under `/var/opt/public/oap` with a user of its own. For the files in `/etc` the Store makes the root file system writable for a moment and read-only again, as it did for the owner's other tools. No program of BMW's is changed; two of its lists get lines, which an uninstall takes out again. By the Store's documentation a new tool's units start only after the next head-unit start | Uninstall the app, then the tool, in the Store. The Store removes all of the above; the tool's `cleanup.js` removes the frame file |
| 7 | **Done 2026-11-20.** The check passed. Restart the head unit once. At that start the Store runs the tool's check: the service starts as `nobody`, loads the engine's libraries once and answers. This is the first time anything of this project runs on the car. If the libraries do not load, the Store takes the tool off again | Owner | The service makes its folder `/var/opt/clucraft-halflife/state` | As step 6 |
| 8 | **Done 2026-11-20**, together with steps 9 and 10 in one run by the owner; read back from the log. **Picture.** Setting "Sound" off, no pad plugged in. Open the app: the launcher's checks say what was found. Start a new game, look, hold the controller a second to leave (if the knob does not reach the game: the HMI's Back), stop | Owner in the car, Claude reads the app's log | While a game runs: the frame file in `/dev/shm` (memory). Saves and config: on the stick if it is mounted writable, else under that state folder (4.6 MB on the car, 4.3 of it the engine's font cache). The app's log in its data folder, 2 MB at most | Stop the game; uninstalling the tool deletes the state folder |
| 9 | **Done 2026-11-20**: heard by the owner, 0 underruns in the log. **Sound.** Setting "Sound" on, start again | Owner, Claude reads the log | As step 8 | As step 8 |
| 10 | **Done 2026-11-20**: the owner says the controller works, and the log shows the service reading the Xbox pad. **Input.** Pad in, start again: menu with D-pad and A, walk, turn, shoot | Owner, Claude reads the log | As step 8 | As step 8 |
| 11 | **Open.** Two minutes are logged (30 frames a second, half a core, 53 C at most). Ten minutes of the first chapter with "Show frames a second" on: frame rate, CPU, temperature from the log | Owner plays, Claude reads the log | As step 8 | As step 8 |

Claude's own commands on the head unit stay on the ten-command list throughout: after step 6 it only reads (`ls`, `cat`) what the Store wrote and the app's log. It starts, stops and restarts nothing there.

If something goes wrong: the game is a child of the service and the service is one unit. Leaving the app ends the game within 20 seconds. The Store's own safe mode switches every tool off after three head-unit starts that end early.

## Not done yet

- Phase 3: the ten minutes of step 11.
- The self-test that failed once on the car without a reason: tool 0.1.1 tries it again and keeps the reason. Open: the update on the car (the owner's, in the Store), and what the app's log says the next time a run fails.
- Phase 4 (GPU rendering): open whether it is needed. The software renderer held 30 frames a second on half a core at 1280x480 in the tram ride.
- Found on the car, for Phase 5: a save when the game is ended from its own menu; the font cache off the head unit's storage (memory, or none); the picture after an HMI popup.
- The full README (Phase 5). A short one, the licence files and the notices for everything shipped are in place.
- Other pads: Xbox 360, PlayStation, plain HID and wireless dongles are not read.
- A gamepad layout of this project's own. The engine's Xbox layout is used as it is (`native/clucraft-halflife/README.md` lists it); Phase 5 can change it.

## Decisions made so far, for the owner to overrule

1. **The launcher takes touch through the kit**, as plex-idrive's pages do. **The game view claims no touch** unless the setting "Touch in the game's menus" is on; it is off by default, because one owner reported head-unit restarts after claiming touch on older firmware. With it off, a touch on the game leaves the game view.
2. **BACK belongs to the HMI** and leaves the whole app. The way from the game back to the launcher is holding the controller down for a second.
3. **Saves**: on the stick when it is mounted writable; otherwise in `/var/opt/clucraft-halflife/state/base`, the tool's own folder. Not the app's data folder: that is wiped when the app's process dies. Uninstalling the tool deletes saves kept on the head unit.
4. **The service never runs as root.** The engine refuses to. That is why the pad's program runs as `nobody` here and not as nes-idrive runs it.
5. **The app's title is "Half-Life"**, with "unofficial" in its description. Its icon is this project's own drawing, not the game's logo.
6. **Committed binaries.** The Store installs a tool from files in the repository, so `native/clucraft-halflife/bin` (12 MB) is committed.
7. **The gamepad reader is a copy inside this tool**, not a tool shared with nes-idrive: its own service, socket and program file name, as the owner described. `pad.js` and the program's source are kept unchanged so a fix in nes-idrive can be taken over as it is.
8. **The run is logged to the app's log file** on the head unit (2 MB at most, the kit's own limit), because that is the one log the owner's command list can read. About 25 KB an hour of play.
9. **A setting "Sound"**, on by default. Off, the engine opens no sound device and the app asks for no speakers. It is there so the first run on the car can be the picture alone.
10. **A writable stick is tried with one small file when it is found**, to see whether it really takes one, and not again while it stays mounted.

## Notes from the owner

- SSH details for the probe: the ones in the owner's local notes. They stay out of this repository, and so does the probe's raw output.
- The repository is on GitHub as `clucraft/halflife-idrive`, public since 2026-11-20. Ask before each push.
- Saves (2026-11-20): "just save them to the USB stick, if possible". As the car mounts the stick it is not possible: the mount is read-only. Told so, the owner chose the head unit.

## Open questions

Waiting on the owner:

1. ~~The stick's drive letter on the PC, for the copy.~~ Done.
2. ~~Stick and pad plugged into the car, for the second read.~~ Done.
3. OK to run `df` on the unit (it is not on the ten-command list).
4. ~~OK to push the commits made since the last push.~~ Done.
5. ~~Public repository, or a token for the Store?~~ Public.
6. ~~**Saves.**~~ Decided 2026-11-20: on the head unit. The owner wanted them on the stick if possible; the car mounts the stick read-only, and the only way onto it would be a remount by a root step of the service, which changes a mount of the head unit's media player and can damage an exFAT stick when the car cuts the power. So saves stay in `/var/opt/clucraft-halflife/state/base` (4.6 MB on the car, of which 4.3 MB is the engine's font cache written at the first start and 0.1 MB saves and settings; deleted when the tool is uninstalled), as built. No remount is built.

Answered by the probe: the controller gate is installed; the unit has `scp`, though tar over ssh stays the plan.

Still open after the probe: the free space; the Mesa version (Phase 4); what the unit does when it gets hot.

## Risks carried forward

- A crash of a process the crash handler does not know restarts the head unit. Three things stand against it: the unit's `LimitCORE=1` (the Store adds its own on top, as seen on plex-idrive's unit), the two programs' names on the crash handler's list (from the head unit's next start after the install), and the engine making itself undumpable. The pad's program has only the first two. Only the engine's own part is tested, and only on the PC.
- The HMI alone keeps about a core and a half busy. The software renderer may not hold 30 frames a second beside it. Its picture is coarse (16-bit colour inside). The GPU renderer stays the plan for Phase 4.
- SmartXbar's buffer is 64 ms. A frame that takes longer than that makes a gap in the sound.
- plex-idrive and this app use the same sound source (287). Only one of them can have the speakers at a time; this app takes them while a game is on the screen and gives them back.
- Head-unit facts that neither the probe nor the owner's other apps cover still come from another owner's car with older firmware: chiefly SmartXbar's behaviour when the route is not connected.
