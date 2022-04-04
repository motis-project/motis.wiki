## Public transit routing algorithms

- **routing**: Multi-criteria version of Dijkstra's algorithm using a
  time-dependent graph
- **csa**: Connection Scan Algorithm
- **tripbased**: Trip-Based Public Transit Routing
- **raptor**: Round-Based Public Transit Routing

## Intermodal routing

- **intermodal**: Computes optimal connections using a base routing algorithm
  (routing or tripbased) and footpaths (using ppr), bikes and cars (using osrm)
- **osrm**: [Open Source Routing Machine](http://project-osrm.org/) wrapper used
  for bike and car routing
- **ppr**: [Per Pedes Routing](https://github.com/motis-project/ppr) wrapper
  used for pedestrian routing
- **parking**: Parking database and calculation of pedestrian routes between
  parking lots and stations (using ppr)

## Lookup

- **address**: Geocoder (address -> geo coordinates), used for address input
- **guesser**: Station lookup by (partial) name, used for station input
- **lookup**: Various lookup APIs (stations near geo coordinates etc.)

## Support for real-time updates

- **ris**: Handles real-time updates in various formats (RISML, GTFS-RT,
  RI Basis) and converts them to a common format
- **rt**: Receives updates from the ris module, updates the time-dependent
  graph and stores delay information

For more information see [[Real Time Updates]].

## Real-time train visualization (map)

- **path**: Calculates and provides route path information
- **railviz**: Provides estimated train position information and
  train lookup
- **tiles**: [Vector tile server](https://github.com/motis-project/tiles)

## Connection checking

- **cc**: Simple check if all interchanges in a connection are still valid
- **revise**: Checks if a connection is still valid and returns an updated
  connection with current delay and rerouting information
