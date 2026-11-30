# battleship-montana reference confirmation

Clean canonical job `96aedb31-6840-4b5c-9a52-e5a95fe0327b`, branch `main`, revision 0. Checkpoint `81d07905-fe3e-42b0-8167-729f3085f975`. SHA-256 `b6bb00327818a61b48d8ae36cf1d53ce3c417853684ed2fed5ffd66ff78efdf1`.

George Le's requested decision applies to the reference selection and proposed form at this checkpoint. Technical validation is pending. Visual recommendation is unevaluated. Human approval is pending.

## Silhouette and size

A wide, deep belt encloses the keel. Stepped triple-gun mounts frame the tower bridge. Broadside secondaries and a forward spinal collar remain visible.

The complete visible model targets 102.1 × 25.7 × 33.5 m in length, width and height, each within ±15%. George Le authorized geometry to extend beyond the gameplay ellipsoid. Use the ship origin, +Y up and −Z forward in delivery space.

Proposed design choice — step the belt at its ends and use a dark collar around the spinal muzzle.

[Four-view game reference](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.battleship.montana.jpg)

## References

- Current procedural Battleship (BB-72 programme), Montana hull (Line of Battle) (four views: bow quarter, port profile, plan, bow-on): subject silhouette, layout and mount positions, not finish quality Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.battleship.montana.jpg)
- Builder and design notes for the current Battleship (BB-72 programme), Montana hull (Line of Battle) Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/src/render/fleet.ts)
- Spacer: Broadside FormSeed request program: written Grounded realistic style brief, facing-group and anchor conventions, requester decisions of 2026-11-29 Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/README.md)
- Measured bounds, triangle counts and mount, engine and PDC positions of every current procedural hull Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/tools/formseed/hull-measurements.json)
- U.S. Navy, National Archives 80-G-K-14182. Large enclosed battery housing, smaller mounts positioned below the turret silhouette. Official U.S. Navy photograph, U.S. public domain. Visual reference.. [Source](https://www.history.navy.mil/our-collections/photography/numerical-list-of-images/nara-series/80-g-k/80-G-K-14000/80-G-K-14182.html)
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
| turret-fore-1 | hull-root | 0 | 7.7 | -36 |
| turret-fore-2 | hull-root | 0 | 10.5 | -28 |
| turret-fore-3 | hull-root | -6.2 | 13.1 | -20 |
| turret-fore-4 | hull-root | 6.2 | 13.1 | -20 |
| turret-aft-1 | hull-root | 0 | 7.7 | 32 |
| turret-aft-2 | hull-root | 0 | 10.5 | 24 |
| turret-aft-3 | hull-root | -6.2 | 13.1 | 15.5 |
| turret-aft-4 | hull-root | 6.2 | 13.1 | 15.5 |
| pdc-1 | hull-root | -11 | 4.4 | -20 |
| pdc-2 | hull-root | 11 | 4.4 | -20 |
| pdc-3 | hull-root | -11 | 4.4 | 22 |
| pdc-4 | hull-root | 11 | 4.4 | 22 |
| engine-1 | hull-root | -7 | -1 | 53.9 |
| engine-2 | hull-root | -2.4 | -1 | 53.9 |
| engine-3 | hull-root | 2.4 | -1 | 53.9 |
| engine-4 | hull-root | 7 | -1 | 53.9 |
| muzzle | hull-root | 0 | -1 | -54 |
| secondary-1 | hull-root | -13.2 | 7.7 | -26 |
| secondary-2 | hull-root | -13.2 | 7.7 | -10 |
| secondary-3 | hull-root | -13.2 | 7.7 | 8 |
| secondary-4 | hull-root | -13.2 | 7.7 | 24 |
| secondary-5 | hull-root | 13.2 | 7.7 | -26 |
| secondary-6 | hull-root | 13.2 | 7.7 | -10 |
| secondary-7 | hull-root | 13.2 | 7.7 | 8 |
| secondary-8 | hull-root | 13.2 | 7.7 | 24 |
| comp-engines | hull-root | 0 | 0 | 37.9 |
| comp-reactor | hull-root | 0 | 0 | 19.7 |
| comp-aft-battery | hull-root | 0 | 6 | 21.2 |
| comp-fore-battery | hull-root | 0 | 6 | -21.2 |
| comp-pdc | hull-root | 0 | -5 | -9.1 |
| comp-bridge | hull-root | 0 | 8 | 0 |
| comp-torpedo-bay | hull-root | 0 | 0 | -39.4 |

## Review evidence

The source review will cover bow quarter, port profile, plan, bow-on, stern quarter and underside. Facing masks and battle-distance views will supplement the form audit. The first geometry checkpoint will also require dimension validation and a deterministic render baseline.
