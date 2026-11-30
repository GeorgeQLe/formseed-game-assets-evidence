# carrier-spine reference confirmation

Clean canonical job `8eeec06c-eecb-41d8-9243-bfa2cf32bddc`, branch `main`, revision 0. Checkpoint `905d3392-73ba-4fd3-9c93-d71ee714d29b`. SHA-256 `a750fb17807d78b41c595d9a62e66a02ed5ebc009f70c4614e6a849c53f8b221`.

George Le's requested decision applies to the reference selection and proposed form at this checkpoint. Technical validation is pending. Visual recommendation is unevaluated. Human approval is pending.

## Silhouette and size

Twin deep magazines flank an open centerline. Two parallel launch lanes lead forward. A low bow crosspiece, ventral recovery opening and stern radiator stack identify the carrier.

The complete visible model targets 84.3 × 19.6 × 23 m in length, width and height, each within ±15%. George Le authorized geometry to extend beyond the gameplay ellipsoid. Use the ship origin, +Y up and −Z forward in delivery space.

Proposed design choice — chamfer the forward magazine shoulders to frame the open lane.

[Four-view game reference](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.carrier.spine.jpg)

## References

- Current procedural Shepherd-class light carrier (CVL), Spine Carrier hull (Ceres Yards) (four views: bow quarter, port profile, plan, bow-on): subject silhouette, layout and mount positions, not finish quality Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/current-hulls/player.carrier.spine.jpg)
- Builder and design notes for the current Shepherd-class light carrier (CVL), Spine Carrier hull (Ceres Yards) Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/src/render/fleet.ts)
- Spacer: Broadside FormSeed request program: written Grounded realistic style brief, facing-group and anchor conventions, requester decisions of 2026-11-29 Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/docs/formseed/README.md)
- Measured bounds, triangle counts and mount, engine and PDC positions of every current procedural hull Project-owned. [Source](https://github.com/GeorgeQLe/spacer-broadside/blob/a92cdcc55d8fce5a9aff9ac73f84f190eb9db483/tools/formseed/hull-measurements.json)
- Hannah Kantner, U.S. Navy, USS Nimitz. Long open operating surface with equipment concentrated along the edges. DVIDS public domain, subject to published use restrictions. Visual reference.. [Source](https://www.dvidshub.net/image/8986652/aircraft-rest-flight-deck-nimitz)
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
| pdc-1 | hull-root | -7.5 | 4.4 | 20 |
| pdc-2 | hull-root | 7.5 | 4.4 | 20 |
| pdc-3 | hull-root | 0 | 5.1 | -35 |
| pdc-4 | hull-root | 0 | 5.1 | 32 |
| engine-1 | hull-root | -4.6 | 0 | 43.1 |
| engine-2 | hull-root | 0 | 0 | 43.1 |
| engine-3 | hull-root | 4.6 | 0 | 43.1 |
| comp-engines | hull-root | 0 | 0 | 30.3 |
| comp-reactor | hull-root | 0 | 0 | 15.8 |
| comp-aft-battery | hull-root | 0 | 6 | 17 |
| comp-fore-battery | hull-root | 0 | 6 | -17 |
| comp-pdc | hull-root | 0 | -5 | -7.3 |
| comp-bridge | hull-root | 0 | 8 | 0 |
| comp-torpedo-bay | hull-root | 0 | 0 | -31.5 |

## Review evidence

The source review will cover bow quarter, port profile, plan, bow-on, stern quarter and underside. Facing masks and battle-distance views will supplement the form audit. The first geometry checkpoint will also require dimension validation and a deterministic render baseline.
