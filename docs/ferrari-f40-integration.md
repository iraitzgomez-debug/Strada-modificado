# Ferrari F40 integration plan

Status: preparation only. This branch does not yet add a selectable car or change runtime behaviour.

## Goal

Add a distinct Ferrari F40-inspired late-1980s mid-engine sports car to STRADA with a dedicated original 3D body, wheel geometry, materials, lights and matching handling. Keep the upstream repository untouched.

## What the repository currently expects

- `src/motor.js` defines three player cars in `lineup` and loads binary geometry from `public/models/{id}.car` and `public/models/{id}-lite.car`.
- The custom STR1 binary model packet includes body and wheel geometry, per-vertex finish tags, and vehicle dimensions. It is not a standard GLTF/GLB file.
- `art/coachwork.py` is the Blender authoring/export pipeline for the vehicle packets.
- `src/chassis.js`, `src/ride.js`, `src/thermals.js` and `src/contact.js` use car IDs to select physics, suspension, braking and collision data.
- `src/fleet.js` and `src/traffic.js` also use IDs 0–5 for the three player models and three traffic variants. ID 3 is therefore not a safe new player-car ID without a wider refactor.
- `src/renderer.js`, `src/menu.js` and `src/main.js` are additional integration points for loading and selecting cars.

## Implementation sequence

1. **Reserve a non-conflicting player ID.** Update the player-car data model so player IDs are not assumed to be the same as the traffic variant IDs. Audit uses of `carId`, `variant`, `id % 3`, `lineup[id]` and fixed-length fleet arrays.
2. **Author the original mesh in Blender.** Create the F40-inspired wedge body, low nose, pop-up headlamp details, side air intakes, rear louvres, rear wing, glass, lamps, cabin, wheels and brake hardware in the coordinate system expected by `art/coachwork.py`. Do not reuse ripped game assets or unlicensed CAD meshes.
3. **Export full and lite packets.** Preserve the STR1 packet header, geometry group layout, finish-tag convention and dimension metadata consumed by `vehicleData()`. Generate both `public/models/{new-id}.car` and `public/models/{new-id}-lite.car`.
4. **Add handling data.** Add a dedicated `lineup` entry and chassis setup for a rear-mid-engine, rear-wheel-drive car with period-correct mass and gearing; add matching ride wheel offsets, brake thermal parameters and collision hull.
5. **Wire the garage and renderer.** Ensure the new entry appears in Change car, loads the new packets, gets the correct paint and camera framing, and can be saved/restored without changing existing selections.
6. **Verify traffic compatibility.** Confirm the three traffic models and their variants still load correctly, and that mirrors/LOD do not accidentally use the F40.
7. **Test before merge.** Run the project test suite, shader verification, production build and Blender export pipeline. Smoke-test garage switching, driving, collisions, weather, photo mode, race and time trial.

## Important limitation

A selectable F40 cannot safely be added by changing only the `lineup` array: the game would request missing binary model files and several simulation subsystems would use the wrong car's dimensions or tuning. This documentation commit is intentionally a preparation step, not a claim that the vehicle is already implemented. The integration should only be marked complete after the generated model packets and all runtime changes are committed and tested.

## Acceptance checklist

- [ ] Dedicated original full-resolution and lite model packets exist.
- [ ] F40 appears in the car selector and can switch to/from each existing player car.
- [ ] Existing traffic variants remain unchanged.
- [ ] Save/load works with the F40 selected.
- [ ] Chassis, suspension, tyres, brakes and collision hull use the new car's parameters.
- [ ] Tests, shaders, production build and Blender export pass.
- [ ] Browser smoke tests pass for garage, driving, weather, photo mode, race and time trial.
