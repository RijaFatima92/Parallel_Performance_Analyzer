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

## Results table
<!-- PASTE the table printed in your terminal here -->

## Figures
![Time](figures/1_time_vs_p.png)
![Speedup](figures/2_speedup_vs_p.png)
![Efficiency](figures/3_efficiency_vs_p.png)
![Overhead](figures/4_overhead_vs_p.png)
![Dashboard](figures/5_dashboard.png)

## Analysis
<!-- Write ≥ 250 words using YOUR numbers. Outline to follow:
1. Overhead sources: process creation/IPC (pickling jobs, pool.map), RNG-stream setup, memory bandwidth contention,
   OS scheduling; T_o = p·T_P − T_S grows with p. Note that p=8 on a machine with fewer than 8 physical cores
   oversubscribes the CPU, so speedup flattens.
2. Efficiency trend: E falls as p rises for small n (overhead dominates) and improves with larger n
   (computation/communication ratio grows) – the Amdahl/Gustafson effect.
3. Scalability limits: Amdahl bound S ≤ 1/f; the serial fraction f from the table (rising f with p means overhead
   that grows with p, not just a fixed serial part – Karp–Flatt interpretation). Mention the isoefficiency
   estimate: n must grow roughly linearly with p to hold E ≥ 0.6.
4. What the speedup curve says: the gap between measured and ideal-linear line gives the non-parallel fraction;
   Monte-Carlo is embarrassingly parallel (only a single integer reduce), so f should be small for large n.
-->
