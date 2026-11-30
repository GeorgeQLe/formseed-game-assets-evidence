# halberd-line-cruiser reference confirmation

Clean canonical job `89639fd0-d6a7-4072-b58d-7e945340b99c`, branch `main`, revision 0. Checkpoint `7fe474f4-e98e-4c16-8420-2c868615804b`. SHA-256 `0cf86e546c003956bc676325fac806a4e1722ce3f12282f64e100a14505ce9f9`.

George Le's requested decision applies to the reference selection and proposed form at this checkpoint. Technical validation is pending. Visual recommendation is unevaluated. Human approval is pending.

## Silhouette and size

A pointed bow, broad rectangular spine and central citadel separate two stepped banks of three turrets. Long side belts carry hatch rows. Flat radiator wings flank the drive block.

The complete visible model targets 73.7 × 31 × 27 m in length, width and height, each within ±15%. George Le authorized geometry to extend beyond the gameplay ellipsoid. Use the ship origin, +Y up and −Z forward in delivery space.

Proposed design choice — use shallow bevels along the heavy belt and leave relief behind the radiator panels.

[Four-view game reference](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.halberd.line.jpg)

## References

- Current procedural Halberd-class patrol cruiser, Line Cruiser hull (Classic) (four views: bow quarter, port profile, plan, bow-on): subject silhouette, layout and mount positions, not finish quality Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.halberd.line.jpg)
- Builder and design notes for the current Halberd-class patrol cruiser, Line Cruiser hull (Classic) Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/src/render/designs.ts)
- Spacer: Broadside FormSeed request program: written Grounded realistic style brief, facing-group and anchor conventions, requester decisions of 2026-11-29 Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/README.md)
- Measured bounds, triangle counts and mount, engine and PDC positions of every current procedural hull Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/tools/formseed/hull-measurements.json)
- U.S. Navy, National Archives 80-G-K-14182. Large enclosed battery housing, smaller mounts positioned below the turret silhouette. Official U.S. Navy photograph, U.S. public domain. Visual reference.. [Source](https://www.history.navy.mil/our-collections/photography/numerical-list-of-images/nara-series/80-g-k/80-G-K-14000/80-G-K-14182.html)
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
| turret-fore-1 | hull-root | 0 | 5.7 | -21 |
| turret-fore-2 | hull-root | 0 | 7.5 | -14.5 |
| turret-fore-3 | hull-root | 0 | 9.3 | -8 |
| turret-aft-1 | hull-root | 0 | 5.8 | 21 |
| turret-aft-2 | hull-root | 0 | 7.5 | 14.5 |
| turret-aft-3 | hull-root | 0 | 9.3 | 8 |
| pdc-1 | hull-root | -10 | 1 | -13.4 |
| pdc-2 | hull-root | -10 | 1 | 6.6 |
| pdc-3 | hull-root | 10 | 1 | -13.4 |
| pdc-4 | hull-root | 10 | 1 | 6.6 |
| engine-1 | hull-root | -3.8 | 1.5 | 36.4 |
| engine-2 | hull-root | 3.8 | 1.5 | 36.4 |
| engine-3 | hull-root | 0 | -2.4 | 36.4 |
| comp-engines | hull-root | 0 | 0 | 25 |
| comp-reactor | hull-root | 0 | 0 | 13 |
| comp-aft-battery | hull-root | 0 | 6 | 14 |
| comp-fore-battery | hull-root | 0 | 6 | -14 |
| comp-pdc | hull-root | 0 | -5 | -6 |
| comp-bridge | hull-root | 0 | 8 | 0 |
| comp-torpedo-bay | hull-root | 0 | 0 | -26 |

## Review evidence

The source review will cover bow quarter, port profile, plan, bow-on, stern quarter and underside. Facing masks and battle-distance views will supplement the form audit. The first geometry checkpoint will also require dimension validation and a deterministic render baseline.
