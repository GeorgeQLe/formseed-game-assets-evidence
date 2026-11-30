# javelin-wasp reference confirmation

Clean canonical job `07d98d6a-8810-4f17-a87e-82bf1200ea2e`, branch `main`, revision 0. Checkpoint `fbbb2304-246e-4f47-8e07-dafb4b86ee9b`. SHA-256 `e939fd38d10a6257285f0e34bcd9a0bf8ff7ed52dec5bb6faca4e453bd0b5f04`.

George Le's requested decision applies to the reference selection and proposed form at this checkpoint. Technical validation is pending. Visual recommendation is unevaluated. Human approval is pending.

## Silhouette and size

A short wedge carries a two-by-four hatch bank ahead of a compact bridge. Swept radiator panels widen the stern. Two drive pods define the rear silhouette.

The complete visible model targets 51 × 24.7 × 14.4 m in length, width and height, each within ±15%. George Le authorized geometry to extend beyond the gameplay ellipsoid. Use the ship origin, +Y up and −Z forward in delivery space.

Proposed design choice — set the eight hatch covers into one shallow recessed rim.

[Four-view game reference](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.javelin.wasp.jpg)

## References

- Current procedural Javelin-class missile frigate, Wasp hull (Classic) (four views: bow quarter, port profile, plan, bow-on): subject silhouette, layout and mount positions, not finish quality Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.javelin.wasp.jpg)
- Builder and design notes for the current Javelin-class missile frigate, Wasp hull (Classic) Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/src/render/designs.ts)
- Spacer: Broadside FormSeed request program: written Grounded realistic style brief, facing-group and anchor conventions, requester decisions of 2026-11-29 Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/README.md)
- Measured bounds, triangle counts and mount, engine and PDC positions of every current procedural hull Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/tools/formseed/hull-measurements.json)
- Eric Parsons, U.S. Navy, USS Hopper. Repeated rectangular hatch outlines integrated into one low deck panel. DVIDS public domain, subject to published use restrictions. Visual reference.. [Source](https://www.dvidshub.net/image/9863092/combat-system-tuneup-tours-tap-uss-hopper-ddg-70-visits-naval-surface-warfare-center-port-hueneme-division)
- Keenan Daniels, U.S. Navy. Compact independently mounted point-defence silhouette on a pedestal. DVIDS public domain, subject to published use restrictions. Visual reference.. [Source](https://www.dvidshub.net/image/5528017/nimitz-sailor-inspects-ciws-gun-mount)
- NASA Expedition 38 crew, ISS038-E-024901. Thin segmented radiator surfaces supported separately from the primary body. NASA imagery usage guidelines. Reference only.. [Source](https://www.nasa.gov/image-article/station-solar-arrays-radiator-panels/)

The Expanse, Battlestar Galactica and Dreadnought contribute broad visual direction only. All spacecraft geometry and markings will be original.

## Component and isolation plan

Place six disjoint, independently selectable plate sets under the ship origin. Assign faces by dominant outward normal in delivery space. Group non-armour surfaces as fittings and preserve the separate yaw transforms for every declared mount. Keep fixed supports with the hull and barrels with their own rotating heads. The proposed blockout uses simple enclosed forms and hard-surface bevels.

Check source and review-export selection, hide each facing, compare masks from opposite views, and exercise a controlled isolated edit on a disposable candidate. Inspect adjoining faces from below as well as above. Verify the neutral barrel axis and the yaw pivot on each rotating group.

### Requested positions in ship-local metres

The following are targets. Record actual positions after authoring.

| Node | Parent from request | X | Y | Z |
|---|---|---:|---:|---:|
| hull-root | — | 0 | 0 | 0 |
| armor-bow | hull-root | 0 | 0 | 0 |
| armor-stern | hull-root | 0 | 0 | 0 |
| armor-port | hull-root | 0 | 0 | 0 |
| armor-starboard | hull-root | 0 | 0 | 0 |
| armor-dorsal | hull-root | 0 | 0 | 0 |
| armor-ventral | hull-root | 0 | 0 | 0 |
| fittings | hull-root | 0 | 0 | 0 |
| pdc-1 | hull-root | 0 | -4.3 | -6 |
| pdc-2 | hull-root | 3.4 | 4.6 | 14 |
| pdc-3 | hull-root | -3.4 | 4.6 | 14 |
| engine-1 | hull-root | -2.6 | 0 | 25.1 |
| engine-2 | hull-root | 2.6 | 0 | 25.1 |
| launch-cells | hull-root | 0 | 5.9 | -2.5 |
| comp-engines | hull-root | 0 | 0 | 18.2 |
| comp-reactor | hull-root | 0 | 0 | 9.5 |
| comp-aft-battery | hull-root | 0 | 6 | 10.2 |
| comp-fore-battery | hull-root | 0 | 6 | -10.2 |
| comp-pdc | hull-root | 0 | -5 | -4.4 |
| comp-bridge | hull-root | 0 | 8 | 0 |
| comp-torpedo-bay | hull-root | 0 | 0 | -18.9 |

## Review evidence

The source review will cover bow quarter, port profile, plan, bow-on, stern quarter and underside. Facing masks and battle-distance views will supplement the form audit. The first geometry checkpoint will also require dimension validation and a deterministic render baseline.
