# JourneySafe UK — Coach Routing Safety Plan

Status: engineering plan only. This document does not mean coach-safe routing is implemented or approved.

## Recommended routing-engine candidate

Evaluate **Valhalla**, self-hosted, as the first open-source routing-engine candidate.

Why it is a candidate:
- Valhalla is an open-source routing service intended for integration into web and mobile applications.
- Its `bus` costing mode checks bus access on roads.
- Its `auto`, `bus`, `taxi` and `truck` costing options accept explicit vehicle height, width, length and weight.
- Its route-location search filter supports excluding edges where recorded restrictions exceed the configured vehicle's dimensions/weight, including height, width, length, weight, axle load and axle count.

Official references:
- https://valhalla.github.io/valhalla/api/route/api-reference/
- https://github.com/valhalla/valhalla

This is a promising technical fit, **not proof that it can safely route every UK coach**. A routing engine can only apply restriction information that exists in its source data and is correctly imported and interpreted.

## Initial coach profile for test configuration

The current app contains user-supplied planning values for a Scania Irizar i6:
- Height: 3.7 m
- Width: 2.55 m
- Length: 14 m
- Gross weight: 14 tonnes

These values must be checked against the actual vehicle plate, registration/vehicle documents and operator records. Gross weight alone is not enough for all restrictions: axle count and axle loads may also matter. Do not assume a generic coach has these values.

A prototype Valhalla request should use `costing: "bus"` and explicitly pass the confirmed height, width, length and weight. It should also enable the documented restricted-edge exclusion filter. Exact request shape and behaviour must be verified against the deployed Valhalla version before implementation.

## Data-source decision

1. Use OpenStreetMap as an initial development dataset only, with attribution and explicit data-quality warnings.
2. Investigate Ordnance Survey Routing and Asset Management Information (OS RAMI) as a more authoritative Great Britain road-network/restrictions source. OS describes coverage of routing hazards and height, weight, width, turn and time restrictions, plus structures such as bridges.
3. OS provides free sample data and a Data Exploration Licence route; production access, licence terms, permitted redistribution and cost must be confirmed before use.

Official OS reference: https://www.ordnancesurvey.co.uk/products/os-routing-asset-management-information

Do not merge OS data into the live app until its licence and technical compatibility have been checked. Keep source, version/date, direction, vehicle applicability and confidence for each imported restriction.

## Required safety behaviour

- Never describe a route as safe, clear or guaranteed coach-suitable.
- Never treat a missing restriction record as permission to use a road.
- Never display green clearance markers.
- Show the routing engine, map-data source and last data update date.
- Explain that restrictions may be missing, conditional, directional or temporary.
- If vehicle dimensions are missing, unconfirmed or invalid, do not calculate a coach route.
- If routing service or restriction data is unavailable, fail closed: do not fall back silently to car routing.
- If a route cannot be calculated under the restrictions, say so; do not silently relax restrictions.
- Keep official road signs, operator instructions and current authority information paramount.
- Driver interaction and route testing must be performed while safely parked.

## Validation gates before any driver navigation beta

1. Confirm the actual test coach dimensions, gross weight, axle count and axle loads from authoritative vehicle records.
2. Build a private Valhalla test service; do not depend on an undocumented public demo endpoint for a production app.
3. Verify the exact bus-costing request and that height, width, length and weight are enforced as expected.
4. Create controlled test cases for low bridges, narrow roads, weight limits, bus/HGV access, one-way roads, turn restrictions, conditional restrictions and direction-specific restrictions.
5. Test missing-data cases deliberately. The system must not imply clearance when a restriction is absent from the map.
6. Compare routes against authoritative records and have qualified coach operators review them.
7. Conduct controlled, supervised tests before any live-road driver trial.
8. Only after independent safety review should spoken instructions or active navigation be considered.

## Current app status

JourneySafe UK remains a PWA prototype. Its existing OSRM route preview is a standard car-route preview. GPS following is a location/distance preview only. Neither is coach-safe navigation, and no turn-by-turn driving instructions should be shown until all validation gates are passed.
