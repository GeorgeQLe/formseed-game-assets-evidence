# longbow-needle reference confirmation

Clean canonical job `88c156bc-fa95-441d-af80-d914b68f1a93`, branch `main`, revision 0. Checkpoint `e43a8d2a-4db5-4bf5-b3f1-2e2d0a56d16c`. SHA-256 `c9bbaf86de8fea3899d4c5fd17b59efacd6629f26b15a401fd72e917f4178135`.

George Le's requested decision applies to the reference selection and proposed form at this checkpoint. Technical validation is pending. Visual recommendation is unevaluated. Human approval is pending.

## Silhouette and size

A narrow keel extends through the bow into exposed twin rails. Aft drive block balances the muzzle. Coils interrupt the long rails at distinct intervals.

The complete visible model targets 103.7 × 14.4 × 24.2 m in length, width and height, each within ±15%. George Le authorized geometry to extend beyond the gameplay ellipsoid. Use the ship origin, +Y up and −Z forward in delivery space.

Proposed design choice — leave a dark longitudinal gap between the exposed forward rails.

[Four-view game reference](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.longbow.needle.jpg)

## References

- Current procedural Longbow-class railgun destroyer, Needle hull (Classic) (four views: bow quarter, port profile, plan, bow-on): subject silhouette, layout and mount positions, not finish quality Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.longbow.needle.jpg)
- Builder and design notes for the current Longbow-class railgun destroyer, Needle hull (Classic) Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/src/render/designs.ts)
- Spacer: Broadside FormSeed request program: written Grounded realistic style brief, facing-group and anchor conventions, requester decisions of 2026-11-29 Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/README.md)
- Measured bounds, triangle counts and mount, engine and PDC positions of every current procedural hull Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/tools/formseed/hull-measurements.json)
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
| pdc-1 | hull-root | 3.6 | 5.2 | -20 |
| pdc-2 | hull-root | -3.6 | 5.2 | -20 |
| pdc-3 | hull-root | 3.8 | 5.2 | 24 |
| pdc-4 | hull-root | -3.8 | 5.2 | 24 |
| engine-1 | hull-root | -2.8 | 0 | 50.4 |
| engine-2 | hull-root | 2.8 | 0 | 50.4 |
| muzzle | hull-root | 0 | 0 | -56 |
| comp-engines | hull-root | 0 | 0 | 33.3 |
| comp-reactor | hull-root | 0 | 0 | 17.3 |
| comp-aft-battery | hull-root | 0 | 6 | 18.7 |
| comp-fore-battery | hull-root | 0 | 6 | -18.7 |
| comp-pdc | hull-root | 0 | -5 | -8 |
| comp-bridge | hull-root | 0 | 8 | 0 |
| comp-torpedo-bay | hull-root | 0 | 0 | -34.7 |

## Review evidence

The source review will cover bow quarter, port profile, plan, bow-on, stern quarter and underside. Facing masks and battle-distance views will supplement the form audit. The first geometry checkpoint will also require dimension validation and a deterministic render baseline.
