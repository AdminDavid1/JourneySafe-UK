# JourneySafe UK — Coach Routing Lab (experimental)

This folder is an isolated development/test setup. It is **not connected to the live JourneySafe UK app** and must not be used to guide a real coach.

## What this lab is for

Evaluate whether Valhalla can produce more appropriate bus routes for a coach using the OpenStreetMap data available for Wales. This is a research harness only. A route returned by Valhalla is not proof that a road is suitable or legally accessible for a particular coach.

## Vehicle values currently entered for the test

These are planning values supplied by the project owner and must be checked against the actual vehicle plate, manufacturer documentation and operating conditions before any operational use:

- Height: 3.70 m
- Width: 2.55 m
- Length: 14.00 m
- Gross weight: 14.0 tonnes

Do not assume the 14-tonne value is correct for every loaded condition. Axle count and axle loads have not yet been supplied. The Valhalla bus costing options document height, width, length and weight; do not assume that truck-only axle options are supported by bus costing.

## Start a local Wales test server

Requirements: a computer with Docker Engine and the Docker Compose plugin, plus sufficient disk space and memory for a Wales road graph. The Compose file pins the Valhalla scripted image to version 3.9.1 and limits the service to two threads for a more repeatable, less resource-intensive test.

From this folder, run:

```sh
docker compose up -d
docker compose logs -f valhalla
```

The first start downloads the Wales OpenStreetMap PBF extract and builds routing tiles. This can take time and use substantial disk space. When the service is ready, its local route endpoint is:

```
http://localhost:8002/route
```

Stop the lab with:

```sh
docker compose down
```

The downloaded graph remains in `valhalla-data` on the host.

## Sample request

`sample-bus-route.json` contains a deliberately labelled example request. It uses a sample origin near the previous GPS test and an illustrative destination. The destination is not a recommended journey.

Send the JSON body to the local endpoint using POST, for example:

```sh
curl -sS -X POST 'http://localhost:8002/route' \
  -H 'Content-Type: application/json' \
  --data-binary @sample-bus-route.json
```

The request uses Valhalla's `bus` costing with the entered dimensions and gross weight. The `exclude_restricted` location search filter helps prevent snapping the start/end points onto edges where the costing vehicle exceeds recorded restrictions. The API documentation explicitly notes that this location filter does not consider time-dependent restrictions or restrictions that exempt destination access. Vehicle dimensions and weight are also supplied to the bus costing model, but the actual behavior must be tested against the pinned server version. This is not a substitute for checking the complete route and does not make missing or inaccurate map data safe.

## Known limitations — do not skip

1. **Map data is incomplete.** This lab initially uses the Wales Geofabrik OpenStreetMap extract. Missing height, width, weight, access or turn restriction tags can cause a route to be returned through an unsuitable road.
2. **No official restriction feed is integrated.** OS RAMI and other authoritative sources still need licensing, technical evaluation, provenance and update arrangements.
3. **Bus costing is not a coach certification.** Valhalla's bus costing checks bus access and accepts vehicle height, width, length and weight options, but it cannot guarantee bridge clearance, road geometry, turning space, temporary restrictions, weak structures or local operating rules.
4. **Axle loading is unresolved.** The test profile currently has no verified axle count or axle loads. Do not infer these from gross weight.
5. **Conditional/time-dependent rules need separate validation.** A static route test cannot establish that all time, direction, permit, destination-access or vehicle-class conditions have been handled correctly.
6. **No safety status.** Never display “safe”, “clear”, “coach approved” or green clearance indicators based solely on a returned route.

## Required test gates before integration

- Confirm exact vehicle dimensions, plated gross weight, axle count and axle loads.
- Build a Wales test suite of known low bridges, weight/width restrictions, bus-access exclusions, one-way roads, turn restrictions and narrow/unsuitable roads. Each case needs a trusted source, direction, conditions and review date.
- Confirm Valhalla version and verify actual behavior for every relevant restriction type.
- Compare routes with an independent authoritative restriction source; record false negatives as release blockers.
- Test GPS snapping, off-route recovery, road direction and start/destination edge cases.
- Have an experienced coach operator and an independent road-safety reviewer assess the results.
- Fail closed when data is missing, stale, contradictory or a route cannot be validated.
- Keep experimental routing disconnected from the live app until all gates are passed.

## References

- Valhalla route API: https://valhalla.github.io/valhalla/api/route/api-reference/
- Valhalla Docker images: https://github.com/valhalla/valhalla/tree/master/docker
- Wales OSM extract: https://download.geofabrik.de/europe/great-britain/wales.html
