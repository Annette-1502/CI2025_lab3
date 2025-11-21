This repository contains two Jupyter notebooks implementing and analyzing the Shortest Path problem over a set of automatically generated graph instances.
All graphs are produced using the generator provided by the professor.

# Notebook 1

Notebook 1 applies the classical shortest-path algorithms:
- Dijkstra (when all edge weights are non-negative)
- Bellman–Ford (when negative weights are allowed)

It systematically evaluates all parameter combinations provided in the lab

For each configuration, the notebook:
- Generates the graph
- Determines the correct algorithm (Dijkstra or Bellman–Ford)
- Searches for the shortest path from node 0 to node size−1
- Handles special cases:

1) NEGATIVE_CYCLE (Bellman–Ford detects it)
2) NO_PATH (no route exists)

Stores all results in *notebook1_results.csv*

This notebook provides the ground-truth results since the algorithms are optimal and mathematically correct.

# Notebook 2

Notebook 2 reuses the same graph generator, but instead of deterministic algorithms, it applies Simulated Annealing (SA) as a heuristic search strategy.
For each parameter combination, SA attempts to construct a valid path from the start to the goal node.

The notebook records:
- final path length
- final cost
whether the algorithm found a feasible solution

Results are stored in *notebook2_results.csv*

A small example graph is also visualized to illustrate how SA behaves.

# Numerical Comparison

### 1) When the graph doesn't contain negative cycles

In every configuration where the graph contains only non-negative or well-behaved weights, the two methods  produce exactly the same numerical result.

For example:

- In runs with density 0.2 and noise 0.0, both methods return a cost around **1676**
- With density 0.8 and noise 0.0, the cost for both approaches drops to **200**
- Even when negative values are allowed, as long as the graph contains no negative cycles, both methods converge to identical solutions
  For instance, a configuration with density 0.2, noise 0.1, and negative=True yields **1698** for both approaches

Across all valid instances:

- The **average cost** of deterministic algorithms is approximately **1135**
- The **average cost** of Simulated Annealing is also approximately **1135**  
- The **mean absolute difference** between the two methods across all valid cases is **0**

In other words:
this is a surprisingly strong result, showing that SA performs extremely well on well-structured graphs.


### 2) When the graph contains a negative cycle

The behaviour changes drastically in all configurations where the graph generator (with negative_values=True) produces an actual negative cycle.

### Deterministic method - Notebook 1:
- Bellman–Ford correctly detects the issue and returns **NEGATIVE_CYCLE**,  
  because the shortest path is mathematically undefined.

### Simulated Annealing - Notebook 2:
- It does **not** detect negative cycles
- It may repeatedly traverse the negative cycle and artificially reduce the path cost
- This causes the final cost to become **very negative**, even though no real “shortest path” exists

Concrete observed values:

- In one configuration (density 0.5, noise 0.5), SA returned a cost of about **−386**
- In another configuration (density 0.5, noise 0.8), SA returned a cost of about **−2978**, which is far lower than any real feasible solution

Given that the deterministic method reports *no solution*, while SA finds highly negative “solutions,” the numeric divergence can easily exceed **5000 units** in absolute terms.

This demonstrates that Simulated Annealing becomes unreliable when negative cycles are present, because it treats them as opportunities to continuously reduce the cost.

