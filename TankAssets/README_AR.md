# TankArena Genesis — Tank Asset Collections

## Scope
This directory contains only the two requested model collections:
- 10 lower chassis / hull variants.
- 10 upper turret / weapon variants.

No player controller, enemy AI, weapons logic, combat code, or full legacy game project was copied.

## Source
Original repository: https://github.com/moomencode/TankArena-Vanguard-MK2
Source branch: `sync/tankarena-complete-project-audit`

## Contents
- `Chassis/`: 10 GLB chassis models, 10 per-model parameter JSON files, 40 visual preview PNGs, and a detailed manifest.
- `Turrets/`: 10 GLB turret/weapon models and a detailed manifest.

## Integrity and verification
The binary model and preview files are copied byte-for-byte from the source Git blobs. Their destination Git blob SHA is checked against the source blob SHA after commit.
The source chassis manifest records successful GLTFLoader re-open checks for all ten individual chassis.
The turret source manifest records geometry/pivot metadata but explicitly warns that the turret models were not Godot-import-tested and that mount compatibility needs validation.

## Important integration notes
- Chassis forward direction: `+Z`.
- Turret GLB weapon forward direction: generally `-Z`; use the documented mount orientation correction rather than editing the source GLBs.
- Chassis turret anchor: `TURRET_MOUNT_ANCHOR` at approximately `(0, 1.94, 0)`.
- The turret source manifest notes a provisional base radius and unresolved mount-compatibility checks.
- Turret GLBs have PBR parameter materials, no embedded image textures, and no animation clips according to the source manifest.
- The source chassis manifest describes a combined master GLB, but that master file was not present in the inspected source branch and is therefore not claimed as transferred.

## Not yet verified
This transfer is an asset migration, not a new Godot integration test. The new repository does not yet contain a dedicated tank-asset Godot test project. Importing all 20 models into a clean Godot 4.7.2 project and checking all 100 chassis/turret combinations remains a separate QA task.
