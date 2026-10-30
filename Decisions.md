> Snapshot of [`docs/decisions/README.md`](https://github.com/RunningJoke/reactionButton/blob/707b4a0/docs/decisions/README.md) at commit `707b4a0`, preserved before the docs were compacted. History only: the current specs are in the repository.

# Decisions (ADRs)

Short records of decisions that shape the repo. One file per decision, numbered, never
rewritten: a changed decision gets a new ADR that supersedes the old one.

| # | Decision | Status |
|---|---|---|
| [0001](ADR-0001-Repo-Layout-and-Workflow) | Monorepo layout, labels, squash merges | accepted |
| [0002](ADR-0002-Versions-and-Firmware-Delivery) | Separate version streams; firmware binaries published next to the app (OTA part superseded by 0006) | accepted |
| [0003](ADR-0003-Community-Platform) | Community platform in `platform/`, program schema in `spec/` | proposed |
| [0004](ADR-0004-Platform-Architecture) | Platform: modular monolith, use cases exposed as REST (apps) and MCP (AI clients), magic link + passkeys | proposed |
| [0005](ADR-0005-Live-Results-over-BLE) | Live results over BLE during the game: BLE stays connected on the central (fallback: reports after the game / over USB), decided by hardware test #38: 100 ms interval, central start on a timer | accepted |
| [0006](ADR-0006-No-OTA) | No OTA firmware updates for now; pods are flashed over USB | accepted |

Template: Context · Decision · Consequences.
