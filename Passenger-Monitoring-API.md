The passenger monitoring module (paxmon) tracks passenger groups and provides load information for trips based on capacity data and the tracked passenger groups.

This page describes parts of the paxmon API.

The passenger forecast module (paxforecast) offers a simulation API based on paxmon, see [[Passenger Forecast: Simulation API]].

# Parallel Universes

In order to allow simulation of different scenarios, paxmon offers the ability to freeze and copy the current system state (tracked passenger groups and optionally the real-time schedule as well). The system state is called a universe and multiple parallel universes can be created.

Each universe has an ID (currently a 32 bit unsigned integer). The main universe has ID 0 and can not be destroyed. All MOTIS APIs use the main universe unless they have a `universe` or `schedule` parameter. Simulations should always be run on a forked universe, never on the main universe.

## Universe Creation

To create a new universe, use the `/paxmon/fork_universe` API with a request of type `PaxMonForkUniverseRequest`. It has the following fields:

- `universe` (int): ID of the base universe. This is the universe that is copied. Specify `0` to copy the main universe or a forked universe to create a fork of that universe. The base universe can be destroyed before universes forked from it are destroyed, i.e. forked universes don't depend on their base universe once forked (note that the main universe can't be destroyed).
- `fork_schedule` (bool): If set to true, the schedule is frozen and copied as well. This is required for the simulation of real-time updates or if MOTIS is run in live mode where real-time updates may be applied before the universe is destroyed. If set to false, reuse the schedule of the base universe. Normally, this should always be set to true.

The API returns a `PaxMonForkUniverseResponse` with the following fields:
- `universe` (int): ID of the new universe. Use this for further paxmon and paxforecast API calls. Remember to destroy the universe once it is no longer needed.
- `schedule` (int): Schedule ID of the new universe. Use this for API calls to other modules such as `/routing`. Note that only some API calls accept a `schedule` parameter (most API calls only support the main universe/schedule).

Example API request:

```json
{
  "destination": { "type": "Module", "target": "/paxmon/fork_universe" },
  "content_type": "PaxMonForkUniverseRequest",
  "content": {
    "universe": 0,
    "fork_schedule": true
  },
  "id": 0
}
```

Example API response:

```json
{
  "destination": { "type": "Module", "target": "" },
  "content_type": "PaxMonForkUniverseResponse",
  "content": {
    "universe": 1,
    "schedule": 5
  },
  "id": 0
}
```

## Universe Destruction

A parallel universe must be destroyed when it is no longer needed. To destroy a universe, use the `/paxmon/destroy_universe` API with a request of type `PaxMonDestroyUniverseRequest`. It has the following field:

- `universe` (int): ID of the universe to destroy.

Note that the main universe (ID 0) can't be deleted. The API will return an error in that case or if the universe with the given ID is not found.

If the schedule was forked when creating the universe, the schedule copy is automatically destroyed once all universes using it are destroyed.

Example API request:

```json
{
  "destination": { "type": "Module", "target": "/paxmon/destroy_universe" },
  "content_type": "PaxMonDestroyUniverseRequest",
  "content": {
    "universe": 1
  },
  "id": 0
}
```

Example API response:

```json
{
  "destination": { "type": "Module", "target": "" },
  "content_type": "MotisSuccess",
  "content": {
  },
  "id": 0
}
```

# Trip Load Information

To request load information for a trip, use the `/paxmon/trip_load_info` API with a request of type `PaxMonGetTripLoadInfosRequest` with the following fields:

- `universe` (int): Paxmon universe ID
- `trips` (list of trip IDs): List of trips for which load information should be returned

The API will return a `PaxMonGetTripLoadInfosResponse` with the following fields:

- `load_infos` (array of `PaxMonTripLoadInfo` objects): Load information for each requested trip, in the same order as in the request (i.e. the first entry in this array is the load information for the first trip in the request and so on)
  - `tsi` (`TripServiceInfo` object): Trip information
    - `trip` (`TripId` object): The trip ID
    - `primary_station` (`Station` object): The primary trip station (usually the first scheduled stop)
    - `secondary_station` (`Station` object): The secondary trip station (usually the last scheduled stop)
    - `service_infos` (array of `ServiceInfo` objects): Information about train numbers, categories and lines used by this trip
  - `edges` (array of `PaxMonEdgeLoadInfo` objects): Load information for each trip section
    - `from` (`Station` object): Departure station of this section
    - `to` (`Station` object): Arrival station of this section
    - `departure_schedule_time` (unix timestamp): Scheduled departure time
    - `departure_current_time` (unix timestamp): Current (real-time) departure time
    - `arrival_schedule_time` (unix timestamp): Scheduled arrival time
    - `arrival_current_time` (unix timestamp): Current (real-time) arrival time
    - `capacity_type` (string): Type of capacity information for this section
      - `Known`: Known capacity (see `capacity` field)
      - `Unknown`: No capacity information for this section available
      - `Unlimited`: Unlimited capacity
    - `capacity` (int): Capacity (max. number of passengers) (can only be used if `capacity_type` is `Known`)
    - `passenger_cdf` (array of `PaxMonCdfEntry` objects): [Cumulative distribution function](https://en.wikipedia.org/wiki/Cumulative_distribution_function) (CDF) of the predicted passenger distribution for this section. The list is sorted in ascending order by number of passengers, i.e. the first entry gives the predicted minimum number of passengers and the last entry gives the predicted maximum number of passengers. See below for an example.
      - `passengers` (int)
      - `probability` (float)
    - `updated` (bool): Not used for this API
    - `possibly_over_capacity` (bool): True if this section may be over capacity, false if the maximum number of passengers predicted is within the capacity limits
    - `expected_passengers` (int): Number of passengers according to planned journeys

Example API request:

```json
{
  "destination": { "type": "Module", "target": "/paxmon/trip_load_info" },
  "content_type": "PaxMonGetTripLoadInfosRequest",
  "content": {
    "universe": 0,
    "trips": [
      {
        "station_id": "8000456",
        "train_nr": 789,
        "time": 1569317280,
        "target_station_id": "8000012",
        "target_time": 1569338460,
        "line_id": "42"
      }
    ]
  },
  "id": 0
}
```
Example CDF:

```json
[
  {"passengers": 346, "probability": 0.000001},
  {"passengers": 347, "probability": 0.000099},
  {"passengers": 348, "probability": 0.002215},
  {"passengers": 349, "probability": 0.008703},
  {"passengers": 350, "probability": 0.020646},
  {"passengers": 351, "probability": 0.108284},
  {"passengers": 352, "probability": 0.361393},
  {"passengers": 353, "probability": 0.67878},
  {"passengers": 354, "probability": 0.879659},
  {"passengers": 355, "probability": 0.954554},
  {"passengers": 356, "probability": 0.982668},
  {"passengers": 357, "probability": 0.995667},
  {"passengers": 358, "probability": 0.9994},
  {"passengers": 359, "probability": 0.999935},
  {"passengers": 360, "probability": 0.999995},
  {"passengers": 361, "probability": 1},
  {"passengers": 362, "probability": 1}
]
```

Based on this CDF, the predicted minimum number of passengers is 346 (with a probability of 0.0001%) and the predicted maxmimum number of passengers is 362. The probability that there are 352 or fewer passengers in the trip is 36.1393% etc.