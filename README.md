# PDC-A4-23F-0781: Parallel Performance Analyzer (Monte-Carlo π)

**Workload: Option 3 – Monte-Carlo estimation of π with n samples.**
A NumPy-vectorised serial baseline (T_S) is compared against a `multiprocessing.Pool`
version for p = 1, 2, 4, 8 workers and n = 10⁶, 10⁷, 10⁸ (5 runs each, median reported).
Speedup, efficiency, cost, total overhead and serial fraction are then computed and plotted.
16 GB
## Machine specs
- CPU: Intel  - Cores / threads: i5-1135G7, 4 cores / 2 threads  - RAM: 16 GB  - OS: Windows 11, running Ubuntu 24.04.3 LTS  - Python: 3.12.3


## Install & run (one command)
```bash
pip install -r requirements.txt && python src/main.py
```
(`QUICK=1 python src/main.py` runs a small smoke test.)

[serial]   n=  1,000,000  last pi~3.14137
[parallel] n=  1,000,000 p=1  last pi~3.14259
[parallel] n=  1,000,000 p=2  last pi~3.14264
[parallel] n=  1,000,000 p=4  last pi~3.13965
[parallel] n=  1,000,000 p=8  last pi~3.14075
[serial]   n= 10,000,000  last pi~3.14185
[parallel] n= 10,000,000 p=1  last pi~3.14130
[parallel] n= 10,000,000 p=2  last pi~3.14121
[parallel] n= 10,000,000 p=4  last pi~3.14089
[parallel] n= 10,000,000 p=8  last pi~3.14203
[serial]   n=100,000,000  last pi~3.14134
[parallel] n=100,000,000 p=1  last pi~3.14157
[parallel] n=100,000,000 p=2  last pi~3.14136
[parallel] n=100,000,000 p=4  last pi~3.14131
[parallel] n=100,000,000 p=8  last pi~3.14156
Saved 75 measurements -> /home/rija/PDC_A4/PDC-A4-23F-0781/results/raw_timings.csv

           n  p    T_S(s)    T_P(s)      S      E   Cost(s)    T_o(s)       f
-----------------------------------------------------------------------------
   1,000,000  1    0.0153    0.0173   0.88   0.88    0.0173    0.0020     n/a
   1,000,000  2    0.0153    0.0205   0.75   0.37    0.0410    0.0257  1.6833
   1,000,000  4    0.0153    0.0092   1.66   0.42    0.0367    0.0214  0.4675
   1,000,000  8    0.0153    0.0082   1.87   0.23    0.0654    0.0501  0.4685
  10,000,000  1    0.1330    0.1319   1.01   1.01    0.1319   -0.0011     n/a
  10,000,000  2    0.1330    0.0903   1.47   0.74    0.1806    0.0476  0.3577
  10,000,000  4    0.1330    0.0932   1.43   0.36    0.3730    0.2400  0.6013
  10,000,000  8    0.1330    0.0842   1.58   0.20    0.6736    0.5406  0.5806
 100,000,000  1    1.7249    1.5103   1.14   1.14    1.5103   -0.2146     n/a
 100,000,000  2    1.7249    1.0215   1.69   0.84    2.0429    0.3180  0.1844
 100,000,000  4    1.7249    0.6918   2.49   0.62    2.7672    1.0423  0.2014
 100,000,000  8    1.7249    0.6546   2.64   0.33    5.2368    3.5119  0.2909

Bonus - estimated n needed for E >= 0.6 (isoefficiency, from largest measured n):
  p = 2: n >= 100,000,000
  p = 4: n >= 100,000,000
  p = 8: n >= 305,398,129

## Results table
           n  p    T_S(s)    T_P(s)      S      E   Cost(s)    T_o(s)       f
-----------------------------------------------------------------------------
   1,000,000  1    0.0153    0.0173   0.88   0.88    0.0173    0.0020     n/a
   1,000,000  2    0.0153    0.0205   0.75   0.37    0.0410    0.0257  1.6833
   1,000,000  4    0.0153    0.0092   1.66   0.42    0.0367    0.0214  0.4675
   1,000,000  8    0.0153    0.0082   1.87   0.23    0.0654    0.0501  0.4685
  10,000,000  1    0.1330    0.1319   1.01   1.01    0.1319   -0.0011     n/a
  10,000,000  2    0.1330    0.0903   1.47   0.74    0.1806    0.0476  0.3577
  10,000,000  4    0.1330    0.0932   1.43   0.36    0.3730    0.2400  0.6013
  10,000,000  8    0.1330    0.0842   1.58   0.20    0.6736    0.5406  0.5806
 100,000,000  1    1.7249    1.5103   1.14   1.14    1.5103   -0.2146     n/a
 100,000,000  2    1.7249    1.0215   1.69   0.84    2.0429    0.3180  0.1844
 100,000,000  4    1.7249    0.6918   2.49   0.62    2.7672    1.0423  0.2014
 100,000,000  8    1.7249    0.6546   2.64   0.33    5.2368    3.5119  0.2909

Bonus - estimated n needed for E >= 0.6 (isoefficiency, from largest measured n):
  p = 2: n >= 100,000,000
  p = 4: n >= 100,000,000
  p = 8: n >= 305,398,129

## Figures
![Time](figures/1_time_vs_p.png)
![Speedup](figures/2_speedup_vs_p.png)
![Efficiency](figures/3_efficiency_vs_p.png)
![Overhead](figures/4_overhead_vs_p.png)
![Dashboard](figures/5_dashboard.png)

## Analysis
The Monte-Carlo π workload is embarrassingly parallel: each worker draws its own independent random samples and returns a single integer, the count of points inside the quarter-circle, which is then summed. Even so, the measured speedup stays well below the ideal linear line. For n = 10⁸, speedup rises from 1.69 at p = 2 to 2.49 at p = 4, but only to 2.64 at p = 8. Efficiency therefore falls from 0.84 (p = 2) to 0.62 (p = 4) and 0.33 (p = 8). The near-flat step from p = 4 to p = 8 suggests that the machine has about four effective physical cores, so running eight workers oversubscribes the CPU: the extra processes compete for the same cores and add scheduling cost instead of useful work.

The main overhead sources are process management and inter-process communication in multiprocessing.Pool (pickling job arguments, dispatching them and collecting results), operating-system scheduling, shared memory-bandwidth contention, and load imbalance when some workers finish later than others. Total overhead T_o = p·T_P − T_S grows with p for every n; at n = 10⁸ it rises from 0.32 s (p = 2) to 1.04 s (p = 4) and 3.51 s (p = 8), which is the cost of parallelisation increasing as more processes are added.

Efficiency also depends strongly on problem size. For n = 10⁶ the parallel version is actually slower than serial at p = 2 (S = 0.75, E = 0.37) because the fixed cost of coordinating workers is comparable to the computation itself. At n = 10⁸ the computation dominates and efficiency is much higher at every p. This matches Amdahl's and Gustafson's laws: speedup is good only when the problem size grows along with p. The isoefficiency estimate agrees: keeping E ≥ 0.6 at p = 8 requires about 3.05 × 10⁸ samples, roughly three times the largest n tested.

The experimental serial fraction f at n = 10⁸ is 0.18, 0.20 and 0.29 for p = 2, 4 and 8. It increases with p, so it reflects overhead that grows with p and not only a fixed serial portion (the Karp–Flatt interpretation). By Amdahl's law the maximum speedup is bounded by 1/f, about 3.4 to 5.4 here. The gap between the measured speedup curve and the dashed ideal line shows the parallel fraction is high but not perfect, and that practical scalability is limited by the number of physical cores and by parallel overhead, not by the algorithm. A few results show measurement noise: efficiency above 1 at p = 1 (1.14 at n = 10⁸, with negative T_o) and p = 4 being slightly slower than p = 2 at n = 10⁷. Both come from timing variation, since a one-worker pool does the same work as the serial code, and the median of five runs reduces but does not remove it.
