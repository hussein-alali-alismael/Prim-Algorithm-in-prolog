# Prim Algorithm in Prolog

**Prim Algorithm in Prolog** is a small implementation of Prim's algorithm (minimum spanning tree) written in Prolog. This repository contains the Prolog source (`prim.pl`), a user manual, and examples to help you run and test the implementation.

**Author:** hussein-alali-alismael

## Requirements
- SWI-Prolog (recommended)

## Files
- `prim.pl` — Implementation of Prim's algorithm
- `USER_MANUAL.md` — Detailed usage and examples
- `LICENSE` — MIT License

## Usage
Load the file in SWI-Prolog:

```prolog
?- ["prim.pl"].
```

Graph representation: a list of edges where each edge is `[Vertex1, Vertex2, Weight]`.
Example graph:

```prolog
Graph = [[a,b,3],[a,c,1],[b,c,7],[b,d,5],[c,d,2]].
```

Find a minimum spanning tree starting from `a`:

```prolog
?- prim(a, [[a,b,3],[a,c,1],[b,c,7],[b,d,5],[c,d,2]], Res).
Res = [[a,c,1],[c,d,2],[a,b,3]].
```

> Note: `Res` is a list of edges in the resulting minimum spanning tree.

## Contributing
Feel free to open issues or pull requests. If you'd like me to add tests or CI, tell me and I can scaffold them.

## License
This project is licensed under the MIT License — see `LICENSE` for details.