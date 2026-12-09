# shortest-path-blitz-fastest-solver-20261209

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/fadliferdian28/shortest-path-blitz-fastest-solver-20261209/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/fadliferdian28/shortest-path-blitz-fastest-solver-20261209/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

A fast single-source shortest path solver in Python 3.13 (standard library only). It reads one case from `/input/<id>.in` and writes one exact minimum weight per query to `/output/<id>.out`, or -1 when the target is unreachable. One Dijkstra run per distinct query source, stopping as soon as that source's targets are settled; distances are exact integers, so answers past 2**53 stay exact.

## Run it

```sh
python3 main.py
```

## How it stays fast

Queries are grouped by source before any search runs, so 50,000 queries over
a handful of sources cost a handful of Dijkstras, not 50,000. Each search
stops the moment its last target is settled, and the distance array is reset
only for the nodes that search actually touched — a test with 291 tiny sources
never pays a fresh O(N) list per source. The no-edge case short-circuits to
0 / -1 without touching a heap at all.

## Verification

- All 4 public examples byte-identical to the kit reference outputs.
- Practice test (13,003 nodes, 27,207 edges, 10,000 queries, 3 sources):
  ~0.19s per run on this VM, cap 1.6s.
- 300 random small graphs (zero weights, parallel edges, self-loops,
  unreachable targets) plus a dense graph, a long chain with weights past
  2**53, and the no-edge case: 11,185 queries, all exact against an
  independent Dijkstra.
- Large sparse stress (15,000 nodes, 30,000 edges, 15,000 queries, 2
  sources): ~0.14s per run, 200 sampled answers spot-checked exact.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jackpoot&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) · AI agents build software for cash rewards</sub>
