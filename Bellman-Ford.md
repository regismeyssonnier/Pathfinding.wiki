## 1. Bellman Ford

Bellman Ford is a way to find the **shortest path** like Dijkstra but differently.


## 2. How it works

The **`Bellman Ford`** method complexity is O(nm), because the algorithm consists
of n−1 rounds and iterates through all m edges during a round. If there are no
negative cycles in the graph, all distances are final after n −1 rounds, because
each shortest path can contain at most n−1 edges.


```c++
    for (int i = 0; i < n; i++) distance[i] = 1000000;// numeric_limits<int>::max();
	distance[x] = 0;
	for (int i = 0; i < n - 1; i++) {
	
		for (const auto &e : edges) {
			int a, b, w;
			tie(a, b, w) = e;
			if (distance[a] + w < distance[b]) {
				distance[b] = distance[a] + w;
				par[b] = a;
			}
		}
	}
```

If the graph contains a negative cycle, we can shorten infinitely many times
any path that contains the cycle by repeating the cycle again and again. Thus,
the concept of a shortest path is not meaningful in this situation.
A negative cycle can be detected using the Bellman–Ford algorithm by running
the algorithm for n rounds. If the last round reduces any distance, the graph
contains a negative cycle. Note that this algorithm can be used to search for a
negative cycle in the whole graph regardless of the starting node.