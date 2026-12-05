# Australian Field Utility & Ecological Survey 4WD Rover (`rover-field-utility-4wd`)

> **Work-Packet:** `POIESIS-WP-VEH-01` · **Organization:** [`qualia-poiesis/rover-field-utility-4wd`](https://github.com/qualia-poiesis/rover-field-utility-4wd) · **DID:** `did:q42:design:rover_field_utility_4wd`
> **Domain:** Made World ("World of Man" — Permissive Commons Cooperative Equipment & Civic Infrastructure)
> **Moral & Material Rights:** Protected under UDHR Article 27(2) and ICESCR Article 15(1)(c) (`inalienableMoralRights: true`).

![Australian Field Utility & Ecological Survey 4WD Rover Three-Quarter Preview](previews/three-quarter-view-assumed.png)

## 1. Design Overview & Provenance

- **Class:** `made:UtilityVehicle`
- **SI Dimensions:** `2.86 m (L) × 1.88 m (W) × 2.18 m (H)` · **Mass:** `2340.0 kg`
- **Extraction & Upgrade Lineage:** Extracted & upgraded from C:/github/poiesis/game-demo/crates/rolling-commons-shell/src/{vehicles.rs,vehicle_cabins.rs,vehicle_exterior.rs,vehicle_animation.rs} (rig 4wd) and the Community Grounds 4WD utility rover illustration.

## 2. Authored Sub-Assemblies & Multi-Clip Kinetics (`47` parts, `60` morphism calls)

### Authored Animation Clips & Kinematic Channels (`NLA`, `IK`, `Keyframes`, `Motor FTI`, `XPBD`)
- **`all_terrain_wheel_roll_and_suspension_articulation`** (2.0s @ 30 fps, loop=`True`): 4WD Wheel Rotation, Long-Travel Coil Suspension Jounce & Chassis Pitch
- **`ackermann_front_steering_sweep`** (2.4s @ 30 fps, loop=`True`): Front Axle Ackermann Steering Yaw & Body Roll Coupling
- **`hood_and_expedition_case_service_access`** (3.0s @ 24 fps, loop=`False`): Front Engine Hood Hinge Open & Rooftop Expedition Case Access
- **`bullbar_winch_and_headlight_beam`** (2.5s @ 24 fps, loop=`False`): Front Bullbar Recovery Winch Tensioning & High-Beam Illumination

## 3. Holographic 10D v2 & 7-Layer Multi-Scale Architecture (`L0`–`L6`)

- **`manifest.q42.yaml`**: `yaml-ld-q42/v2` declaring `L0` (Macro Assembly) through `L6` (`L6_QuantumPhysics`).
- **`dist/rover-field-utility-4wd.hmc`**: Bundled Hypermedia Container.
- **`dist/rover-field-utility-4wd.10d` & `dist/rover-field-utility-4wd-pbr.10d`**: Holographic 10D v2 manifolds (`HOLO` `0x0306` + `MID2` + `PROC`).
- **`dist/rover-field-utility-4wd-material.m64` & `dist/rover-field-utility-4wd-field.emf`**: Matter-64 physical constitutive LUT and `Q42EMF64` field.
- **`dist/artefact.q42` & `dist/index.q42`**: Sealed 6-column `NQuin` graphs compiled from `ontology/artefact.n3` and `manifest.q42.yaml`.

## 4. Model Completion Disclosure

In accordance with `model-completion-claims.md`, `dossier/claims.json` records `"reported_status": "incomplete"` pending full 193-row catalogue deliverable enumeration (`CAT-001`..`CAT-193`) across `film`, `open_world_game`, and `cartoon` targets and human visual acceptance review.
