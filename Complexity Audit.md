# Complexity Audit

V is the number of vertices (buildings) and E is the number of undirected edges (connections).

I used an adjacency list because each building is only connected to a few other buildings. An adjacency matrix would use O(V^2) space even for connections that do not exist. The adjacency list uses O(V + E) space. There is one dictionary entry per building and each undirected edge is stored twice, which is still O(E). The closure set takes O(E) space at most when closing actual graph connections. Checking the set takes O(1) time on average.

Dijkstra uses a min-heap to find the building with the lowest current travel time without scanning every building each time. Setting up the distances takes O(V) time. Each edge can be examined from both ends, so examining the neighbors takes O(E) time in the worst case. Each successful distance update adds an entry to the heap. There can be O(E) entries added and removed, with each heap operation taking O(log(E + 1)) time.

The total worst-case time for one route is O(V + E log(E + 1)). For a simple graph, this also fits the commonly used O((V + E) log V) bound for Dijkstra with a binary heap. The distance and parent dictionaries use O(V) space and the heap can use O(E) space because old entries are left in it until they are popped. Rebuilding the path takes at most O(V) time. Each route uses new records, so previous route results are not changed when another route is calculated.
