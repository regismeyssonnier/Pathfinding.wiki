## 1. Floyd Warshall

The Floyd–Warshall algorithm provides an alternative way to approach the
problem of finding shortest paths. Unlike the other algorithms of this chapter, it
finds all shortest paths between the nodes in a single run.
The algorithm maintains a two-dimensional array that contains distances
between the nodes. First, distances are calculated only using direct edges between
the nodes, and after this, the algorithm reduces distances by using intermediate
nodes in paths.

## 2. Implementation 

The advantage of the Floyd–Warshall algorithm that it is easy to implement. The
following code constructs a distance matrix where distance[a][b] is the shortest
distance between nodes a and b.
 First, the algorithm initializes distance using
the adjacency matrix adj of the graph:

```c++
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (i == j) distance[i][j] = 0;
            else if (adj[i][j]) distance[i][j] = adj[i][j];
            else distance[i][j] = 1000000;
        }
    }
```
After this, the shortest distances can be found as follows:
```c++
    for (int k =0; k < n; k++) {
        for (int i = 0; i < n; i++) {
            for (int j =0; j < n; j++) {
                distance[i][j] = min(distance[i][j],distance[i][k] + distance[k][j]);
                
            }
        }
    }

```
The time complexity of the algorithm is O(n^3), because it contains three
nested loops that go through the nodes of the graph.
Since the implementation of the Floyd–Warshall algorithm is simple, the
algorithm can be a good choice even if it is only needed to find a single shortest
path in the graph. However, the algorithm can only be used when the graph is so
small that a cubic time complexity is fast enough.
