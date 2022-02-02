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