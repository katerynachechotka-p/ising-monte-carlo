# ising-monte-carlo

Monte Carlo simulations of the 2D Ising model, built step by step and checked against exact results.

## Plan

1. Metropolis algorithm with checkerboard updates (`metropolis.py`)
2. Wolff cluster algorithm, to beat critical slowing down near T_c
3. Finite-size scaling of the Binder cumulant to locate T_c, compared with Onsager's exact value
4. Autocorrelation times of both algorithms across the phase diagram

## Model

H = -J Σ⟨ij⟩ s_i s_j on an L × L square lattice with periodic boundaries, J = 1, k_B = 1.

Exact critical temperature (Onsager, 1944): T_c = 2 / ln(1 + √2) ≈ 2.269.

## First results (Metropolis, L = 16, 2000 measurement sweeps)

| T | ⟨\|m\|⟩ | Exact m (Yang, 1952) | e per site | Exact e (L → ∞) |
|---|---|---|---|---|
| 1.5 | 0.987 | 0.986 | -1.953 | -1.951 |
| 2.0 | 0.915 | 0.911 | -1.750 | -1.746 |
| 2.5 | 0.382 | 0 | -1.128 | -1.106 |

Above T_c the exact magnetisation is zero; the finite lattice still shows ⟨|m|⟩ > 0, which shrinks as L grows. Finite-size scaling (step 3) uses exactly this effect.

## How to run

```bash
pip install numpy
python metropolis.py
```
