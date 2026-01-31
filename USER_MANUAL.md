# User Manual — Prim Algorithm in Prolog

## Overview
This user manual explains how to use the `prim.pl` implementation of Prim's algorithm. The code is compact and intended for educational and small-scale usage.

## Input format
- Graph: a Prolog list of edges.
- Edge format: `[Vertex1, Vertex2, Weight]` where `Vertex1` and `Vertex2` are atoms and `Weight` is a numeric value.

Example:

```prolog
Graph = [[a,b,3],[a,c,1],[b,c,7],[b,d,5],[c,d,2]].
```

## Main predicate
- `prim(+Start, +Graph, -Res)`
  - Start: the starting vertex (an atom).
  - Graph: list of edges as described above.
  - Res: output list of edges that form the minimum spanning tree (MST).

## How it works (brief)
1. Collects all vertices from edges using `vertices/2`.
2. Tracks visited vertices and expands the MST by selecting the minimum-weight edge that connects a visited vertex to an unvisited vertex (`connected_edges/3` and `min_edge/2`).
3. Repeats until all vertices are visited.

## Examples
Load the file and run:

```prolog
?- ["prim.pl"].
?- Graph = [[a,b,3],[a,c,1],[b,c,7],[b,d,5],[c,d,2]], prim(a, Graph, Res).
Res = [[a,c,1],[c,d,2],[a,b,3]].
```

## Notes & Tips
- Use SWI-Prolog for best compatibility.
- The algorithm implementation assumes an undirected graph represented by edges `[X,Y,W]`.
- The algorithm uses simple lists and recursion; it is not optimized for very large graphs.

## Contact
Author: `hussein-alali-alismael` (GitHub username)

## License
See `LICENSE` for licensing information.