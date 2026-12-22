# LguMaChao

I study how machine learning models behave under different evaluation criteria and how systems move data between processes. My current interests include educational AI and tools that explain course recommendations.

## Machine learning

**[Network containment and LLM evaluation](https://github.com/LguMaChao/network-containment-evaluation)** — I designed and ran 35 trials to test how reliably a model could schedule protective actions on weighted trees. Grouping nodes by depth raised validity from 7/15 to 12/15. The [runnable example](https://github.com/LguMaChao/network-containment-evaluation/blob/main/demo.py) shows why a legal move can still waste a turn.

**[Explainable course ranking](https://github.com/LguMaChao/explainable-course-ranking)** — I wrote the code for a six-person team working with 304 survey responses. Personalization put five more recorded choices in the top five, but eight fewer in first place. The project explores how the goal changes when a student wants a shortlist.

**[Hull Tactical market forecasting](https://github.com/LguMaChao/market-exposure-forecasting)** — I led a two-person team comparing linear regression and LightGBM on 9,021 daily observations. I revisited the validation design to keep feature selection and scaling inside each training fold. The [synthetic notebook](https://github.com/LguMaChao/market-exposure-forecasting/blob/main/experiment.ipynb) shows why lower prediction error can coexist with a lower risk-adjusted score.

## Distributed systems

**[Collective communication on EC2](https://github.com/LguMaChao/collective-benchmarks)** · At what message size does a ring beat a tree? With eight workers, the first ring win in my AllReduce measurements came at 4 MiB. At 64 MiB, median time fell from 1,316 ms to 399 ms. The repository includes the 88 measurements, a plotting script and a separate study of EC2 network paths.

- [TCP and binary RPC](https://github.com/LguMaChao/tcp-binary-rpc) — Follow a nested Python value through a binary codec into a C server. The tests cover 30 connected clients and a million-byte echo.
- [Peer discovery and Chord routing](https://github.com/LguMaChao/overlay-routing) — Compare a hop-limited flood with a finger-table lookup, then see which keys change hands as peers join and leave.

## Software development and testing

**[Library circulation](https://github.com/LguMaChao/library-circulation)** · What happens when two readers request the last copy? I built a bilingual web app and Python client backed by Flask and SQLite. The [concurrency test](https://github.com/LguMaChao/library-circulation/blob/main/test_library.py) starts both requests together and checks that exactly one loan is recorded.

- [MiniRedis testing](https://github.com/LguMaChao/miniredis-testing) — I combined stateful command generation with 120 metamorphic relations to check how related command sequences change database state.

## Gameplay programming

**Spirit in Campus** · C++ · SDL · Team project, private source

I built melee and ranged enemy behavior, including projectile aiming and attack cooldowns. I also worked on character animation, health bars, and temporary invulnerability.

One mechanic changes how enemies behave in a crowd. When two enemies collide, the game can merge them into a larger enemy with a longer reach. I collected collision pairs during the scan and applied the merges afterward so the game could finish iterating before replacing entities.

## Systems and digital logic

- [xv6 scheduling](https://github.com/LguMaChao/xv6-scheduler-lab) — How long does a runnable process wait for the CPU? I compared three scheduling policies using kernel traces from CPU-bound and simulated I/O workloads.
- [xv6 filesystem](https://github.com/LguMaChao/xv6-filesystem) — I expanded file capacity without enlarging the on-disk inode and added symbolic links.
- [Bidirectional shift register](https://github.com/LguMaChao/vhdl-bidirectional-shift-register) — I modeled a four-bit register in VHDL and checked all 64 binary transitions in simulation.

## Networking

**[Adaptive streaming with BOLA](https://github.com/LguMaChao/bola-adaptive-streaming)** · On one fluctuating link, my BOLA-BASIC implementation cut total stall time from 27.34 to 0.78 seconds, including startup. The trade-off was a drop in average bitrate from 3.82 to 1.72 Mbps. The repository includes six scenarios and a decision replay.

- [DNS resolver](https://github.com/LguMaChao/python-dns-resolver) — Follow a query from wire-format decoding through iterative resolution, forwarding, and TTL-based caching.
- [Packet path analysis](https://github.com/LguMaChao/packet-path-analysis) — Trace traffic across routers and VLANs, then replay DNS and HTTP exchanges locally.
