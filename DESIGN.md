# USI Pathfinder Design

## Component diagram

```
CampusMap.py
  WAYPOINTS + EDGES
          |
          v
RunCampus.py ---- builds ----> Graph
  SCHEDULES                     adjacency
      |                         closed_edges
      v                              ^
route_schedule                       |
      |                              |
      v                              |
campus_route ----> dijkstra ----> neighbors
                       |
                       v
                (cost, path) or None
```

## Graph

The graph uses a dictionary where the key is the name of a building and the value is a list of its neighbors and their travel times. Each connection is added in both directions since students can walk either way. Adding a building that already exists does not replace its neighbor list.

The coordinates in CampusMap.py represent the positions of the buildings on the example map. They are not used to calculate travel times because the edges already have weights in minutes.

## Closures

Closed connections are kept in a separate set. Each connection is stored as a frozenset of the two building names so SCI to UC and UC to SCI are treated as the same closure. The original adjacency list stays the same. The neighbors method skips closed connections, and reopening removes the pair from the set.

## Routing and schedules

Each call to campus_route starts Dijkstra with a new distance dictionary, parent dictionary and min-heap. The heap lets the algorithm visit the next building with the lowest known travel time. Whenever a shorter route is found, the distance and parent are updated. Old heap entries are skipped. The parent dictionary is used to build the final path in reverse, then the path is reversed before returning it.

A schedule is a list of building names in the order a student needs to visit them. RunCampus routes each pair of consecutive stops. For example, a schedule of BEC, SCI, UC needs a route from BEC to SCI and another from SCI to UC. With SCI-UC open, the total is 7 minutes. When it is closed, SCI to UC goes through LIB and takes 5 minutes instead of 3. The next route request checks the current closure set, so no old route has to be changed.
