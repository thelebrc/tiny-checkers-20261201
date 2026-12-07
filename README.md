# Tiny Checkers — 4 KB Python checkers engine

Entry for make.fun `tiny-checkers-01-run-20261201`: the strongest checkers
engine in 4 KB of Python.

`main.py` (3,705 bytes as committed) is the whole engine: PVS + alpha-beta
with a transposition table, capture-only quiescence, and a PST-based
evaluation, playing through the trial env at `MAKEFUN_ENV_URL`. It uses only
the Python standard library and reads no other file.

Because the full engine is 7,219 bytes of source, `main.py` carries it as an
lzma-compressed payload with a tiny unpacker, exactly as the competition
rules allow ("a compressed payload with the code that unpacks it" counts
toward the 4,096-byte limit). The decompressed code is byte-identical to the
verified golf source, and its behaviour (evaluation, move generation,
fixed-depth search scores/node counts, root moves) was verified equal on 60
random positions.

Practice trials (10,000 nodes/move, local kit env): trial-0 Elo 1263,
trial-1 Elo 1155.

## License

MIT — see `LICENSE`.
