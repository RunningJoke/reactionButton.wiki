> Snapshot of [`README.md`](https://github.com/RunningJoke/reactionButton/blob/707b4a0/README.md) at commit `707b4a0`, preserved before the docs were compacted. History only: the current specs are in the repository.

# ReactPod

ReactPods are reaction buzzers for training: an ESP32-C3 pod with an 18-LED ring and one big
button. Several pods form a **set**. One pod is the **central** and runs the game program, the
others are **peripherals**. Programs are JSON block graphs; the **Config App** builds,
simulates and uploads them.

**Config App:** https://runningjoke.github.io/reactionButton/ (PWA, works offline, demo pod built in)

**New here?** Read the [user manual](User-Manual): the pod, the games and the app, without technical terms. Coaches: [training guide](Coach-Guide) (layouts, games per goal, a sample session).

| Part | Folder | Docs |
|---|---|---|
| Firmware (PlatformIO, Arduino + ESP-IDF) | [firmware/](https://github.com/RunningJoke/reactionButton/tree/707b4a0/firmware) | [docs/firmware/](Firmware-Overview) |
| Shipped game programs | [firmware/data/](https://github.com/RunningJoke/reactionButton/tree/707b4a0/firmware/data) | [programs.md](Firmware-Programs) |
| Config App (React + TypeScript PWA) | [app/](https://github.com/RunningJoke/reactionButton/tree/707b4a0/app) | [docs/app/spec.md](App-Specification) |
| Reference clients and validator (Python) | [tools/](https://github.com/RunningJoke/reactionButton/tree/707b4a0/tools) | [config-api.md](Firmware-Config-API) |
| PCB (KiCad) and casing (FreeCAD) | [hardware/](https://github.com/RunningJoke/reactionButton/tree/707b4a0/hardware) | |
| User manual, game modes | [docs/user/](https://github.com/RunningJoke/reactionButton/tree/707b4a0/docs/user) | [manual.md](User-Manual) |
| Community platform (Hono + Postgres): **on hold**, see [ADR 0007](ADR-0007-Platform-on-Hold) | [platform/](https://github.com/RunningJoke/reactionButton/tree/707b4a0/platform) | [docs/platform/spec.md](Platform-Specification) |
| Decisions | [docs/decisions/](https://github.com/RunningJoke/reactionButton/tree/707b4a0/docs/decisions) | |

## Quick start

```sh
# firmware (from the repository root)
pio run -d firmware -e NewBoard -t upload      # flash
pio run -d firmware -e NewBoard -t uploadfs    # flash the programs
python tools/reactpod_serial.py monitor        # log over USB

# app
cd app && npm install && npm run dev           # http://localhost:5173
```

In VS Code, open [reactpod.code-workspace](https://github.com/RunningJoke/reactionButton/blob/707b4a0/reactpod.code-workspace) so PlatformIO finds the
firmware project.

## Releases

Firmware, app and hardware are versioned separately: tags `fw-v2.7.0`, `app-v1.0.0`,
`hw-rev1`. Firmware releases carry the binaries (flashed over USB; OTA is not planned, ADR 0006); see
[CONTRIBUTING.md](Contributing).
