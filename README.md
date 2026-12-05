# AnimSync Together

AnimSync Together is an experimental SKSE/CommonLibSSE-NG plugin for Skyrim Special Edition / Anniversary Edition that improves custom animation synchronization between Skyrim Together Reborn clients.

> **Current version: 0.13.0**
>
> v0.13.0 restructures the repository documentation and project handover material. Runtime behavior is intentionally unchanged from v0.12.1 apart from version metadata.

## What it does

Skyrim Together Reborn already handles normal player movement and many native animation states. Custom animation mods can additionally depend on graph variables, custom graph inputs, and Open Animation Replacer (OAR) conditions that are not reproduced on remote STR proxies.

AnimSync Together synchronizes only the explicitly configured missing state:

1. capture profiled graph variables from the local PlayerCharacter;
2. send changed values over STRPluginMessagingAPI;
3. optionally send a profiled custom animation input;
4. resolve the authenticated remote sender to the local STR proxy through STRPM ProxyResolver;
5. apply variables on the proxy;
6. refresh OAR condition state;
7. replay the custom input and let OAR select the installed replacement locally.

It deliberately does **not** globally retransmit locomotion, normal combat, furniture transitions, or other behavior already owned by STR.

## Current features

- STRPM ProxyResolver integration; no proxy guessing.
- Reliable + ordered custom animation channel.
- Data-driven `.rule/.rules` compatibility profiles.
- Profiled graph variables:
  - `bool`
  - `int`
  - `float`
- Profiled animation graph inputs.
- Changed-value deduplication.
- OAR condition-cache refresh.
- OAR replacement diagnostics through `ClipSelection`.
- Startup discovery of OAR `graphVariable` references for diagnostics only.
- Packaged Helmet Toggle 2 profile.
- Helmet Toggle stale hand-marker cleanup on remote STR proxies.

## Rule profiles

Runtime location:

```text
Data/SKSE/Plugins/AnimSyncTogether/Rules/
```

Source profiles live under `config/Rules/`.

Supported directives:

```text
# comment
event CustomAnimationEvent
bool bCustomVariable
int iCustomVariable
float fCustomVariable
```

Only explicit rules are synchronized. OAR variable discovery never auto-enables a variable.

### Included Helmet Toggle 2 profile

```text
event OffsetGPMA
event OffsetGPMAStop
int iGPMAAnimationType
int iGPMAOffsetType
```

Helmet Toggle synchronization was validated in two-client testing during the v0.11.x development series, including cleanup of residual helmets left visible in the remote player's hand.

## Requirements

### Core runtime

- Skyrim Special Edition / Anniversary Edition
- SKSE64
- Skyrim Together Reborn
- STRPluginMessagingAPI v0.8.2 or newer

### For OAR-driven custom animation support

- Open Animation Replacer

Additional requirements depend on the animation mod being synchronized.

Known development/test environment includes Skyrim 1.6.1170 and CommonLibSSE-NG flatrim 3.5.3.

## Installation

1. Install the core requirements.
2. Install AnimSync Together with Vortex or another mod manager.
3. Install the **same AnimSync version and rule profiles on every STR client**.
4. Install matching animation mods on the clients.
5. Launch through the normal SKSE / Skyrim Together workflow.

There is no gameplay ESP and AnimSync itself does not require Nemesis/Pandora generation.

## Build

Known workflow:

```powershell
git pull
.\build_release.bat
```

Expected archive:

```text
dist/AnimSyncTogether-v0.13.0.zip
```

The archive contains the DLL and packaged rule profiles.

## Logging

```text
Documents/My Games/Skyrim Special Edition/SKSE/AnimSyncTogether.log
```

Useful markers:

```text
SyncRules:
OARVarDiscovery:
OARVarCandidate
GraphVarTx
GraphVarRx
AnimInput
AnimTxInput
AnimRxInput
ClipSelection
GPMAState*
GPMAHelmetMarkerCleanup
```

For multiplayer bug reports, collect logs from **both clients from the same test session**.

## Compatibility status

### Validated historically

- Helmet Toggle 2 GPMA selection and animation replay.
- Helmet Equip / Unequip.
- Hood Equip / Unequip.
- Removal of stale `AnimObjectHelmetInvisible` markers on remote proxies.

### In progress

The generic v0.12+ profile/graph-variable engine is the foundation for additional custom animation mods. Smooth Moveset is the next compatibility target discussed for development, but it is **not yet declared supported**.

## Project documentation

The repository is designed to be resumable without previous ChatGPT/Codex memory.

Start here:

- [AGENTS.md](AGENTS.md) — mandatory development rules.
- [docs/INDEX.md](docs/INDEX.md) — documentation map.
- [docs/STATUS.md](docs/STATUS.md) — current state and validation.
- [docs/HANDOVER.md](docs/HANDOVER.md) — immediate handover.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — technical architecture.
- [docs/MEMORY.md](docs/MEMORY.md) — durable project knowledge.
- [docs/DECISIONS.md](docs/DECISIONS.md) — decision history.
- [docs/TESTING.md](docs/TESTING.md) — validation procedures.
- [CHANGELOG.md](CHANGELOG.md) — version history.

## Contributing / compatibility profiles

When adding support for another animation mod:

1. inspect `OARVarCandidate` diagnostics;
2. inspect the mod's OAR conditions/scripts as needed;
3. identify only custom state missing from STR;
4. add a small profile;
5. test in both multiplayer directions;
6. compare local/remote logs and `ClipSelection`.

Do not auto-sync every variable referenced by OAR.

## License

MIT
