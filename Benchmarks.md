
These benchmarks test how many OffsetViews the system can keep in a correct offset under absolute worst case test conditions (all entities teleporting randomly) in a 4ms frametime budget (same as average-case Unity Physics) so you may actually get significantly better performance in a real game as long as your players are not allowed to constantly teleport long distances.

> Note that these tests *do not* run in the main Unity loop, instead they use mock implementations of the `OffsetView` and the `OffsetManager` with similar performance to that expected if they were unity objects. This means that YMMV in an actual Unity game. You can inspect the benchmark implementations under `MultipleViewsSameClientStressTestCloseTogether` and `MultipleViewsSameClientStressTestSpreadOut`.

Once batching is added in `0.4` you can expect the system to be capable of handling much more OffsetViews while keeping the same frametime budget.

### Tests run in *DEBUG* mode in the Unity editor (worst case baseline)
0.3 [ea43df0](https://github.com/hudmarc/FloatingOffset/commit/ea43df0f85b5fdb29bcc48ab4e6cdc450181620b)

```
MultipleViewsSameClientStressTestCloseTogether (11.725s)
---
Stopped at 2000 players with simulated frametime 4ms.
Average: 1.94433333333333ms
Worst: 4.05ms @ 2000 players
Best: 0.116666666666667ms @ 60 players
--- DETAILED PROFILE ---
clear grid & union: 0.0228133333333333ms avg
prune views: 0.06652ms avg
prune unused empty scenes: 0.00102ms avg
populate caches: 0.64135ms avg
add views to hash grid: 0.945681666666667ms avg
populate union-find: 1.05260166666667ms avg
calculate union sums: 0.113865ms avg
aggregate data for each union: 0.10838ms avg
select best union champ: 0.07563ms avg
map champs to winner dict: 0.00156166666666667ms avg
offset scenes past threshhold: 0.00981833333333334ms avg
request scenes/transfers: 0.306533333333333ms avg
finalize offset updates: 0.274045ms avg
```

```
MultipleViewsSameClientStressTestSpreadOut (8.159s)
---
Stopped at 1360 players with simulated frametime 4ms.
Average: 1.98676470588235ms
Worst: 4.08333333333333ms @ 1360 players
Best: 0.116666666666667ms @ 40 players
--- DETAILED PROFILE ---
clear grid & union: 0.024655ms avg
prune views: 0.0445233333333333ms avg
prune unused empty scenes: 0.00213ms avg
populate caches: 0.420788333333333ms avg
add views to hash grid: 0.724273333333333ms avg
populate union-find: 0.601891666666667ms avg
calculate union sums: 0.0573233333333333ms avg
aggregate data for each union: 0.060765ms avg
select best union champ: 0.050655ms avg
map champs to winner dict: 0.13598ms avg
offset scenes past threshhold: 0.352258333333333ms avg
request scenes/transfers: 0.444561666666667ms avg
finalize offset updates: 0.932571666666667ms avg
```

### Tests run in *RELEASE* mode in the Unity Editor. This more closely matches the performance you can expect from a shipped game.
0.3 [ea43df0](https://github.com/hudmarc/FloatingOffset/commit/ea43df0f85b5fdb29bcc48ab4e6cdc450181620b)

```
MultipleViewsSameClientStressTestCloseTogether (11.725s)
---
Stopped at 2000 players with simulated frametime 4ms.
Average: 1.94433333333333ms
Worst: 4.05ms @ 2000 players
Best: 0.116666666666667ms @ 60 players
--- DETAILED PROFILE ---
clear grid & union: 0.0228133333333333ms avg
prune views: 0.06652ms avg
prune unused empty scenes: 0.00102ms avg
populate caches: 0.64135ms avg
add views to hash grid: 0.945681666666667ms avg
populate union-find: 1.05260166666667ms avg
calculate union sums: 0.113865ms avg
aggregate data for each union: 0.10838ms avg
select best union champ: 0.07563ms avg
map champs to winner dict: 0.00156166666666667ms avg
offset scenes past threshhold: 0.00981833333333334ms avg
request scenes/transfers: 0.306533333333333ms avg
finalize offset updates: 0.274045ms avg
```

```
MultipleViewsSameClientStressTestSpreadOut (8.159s)
---
Stopped at 1360 players with simulated frametime 4ms.
Average: 1.98676470588235ms
Worst: 4.08333333333333ms @ 1360 players
Best: 0.116666666666667ms @ 40 players
--- DETAILED PROFILE ---
clear grid & union: 0.024655ms avg
prune views: 0.0445233333333333ms avg
prune unused empty scenes: 0.00213ms avg
populate caches: 0.420788333333333ms avg
add views to hash grid: 0.724273333333333ms avg
populate union-find: 0.601891666666667ms avg
calculate union sums: 0.0573233333333333ms avg
aggregate data for each union: 0.060765ms avg
select best union champ: 0.050655ms avg
map champs to winner dict: 0.13598ms avg
offset scenes past threshhold: 0.352258333333333ms avg
request scenes/transfers: 0.444561666666667ms avg
finalize offset updates: 0.932571666666667ms avg
```

<img width="585" height="371" alt="grafik" src="https://github.com/user-attachments/assets/dd942757-43b7-4f99-825f-c726032e3513" />
<img width="585" height="371" alt="grafik" src="https://github.com/user-attachments/assets/41a7b4b1-2429-4d9b-b8ae-21d424b011be" />
<img width="585" height="371" alt="grafik" src="https://github.com/user-attachments/assets/ba987ced-5056-4170-8f49-ee9d99e57a90" />
