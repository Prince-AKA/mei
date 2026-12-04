#mei
# The Method of Extended Innovations (MEI)

This repository contains the unified MATLAB simulation pipeline (`run_mei_monte_carlo_audited.m`), fixed random seeds, and generated high-resolution figures (`.png`) used to produce all Monte Carlo benchmarks, verification tables (Tables I–II), and spectral threshold plots (Figures 1–2, plus a supplementary signed-perturbation sweep) in:

> **The Method of Extended Innovations: Perturbation-Regularized Rank-2 Matrix Residuals for Directional Gain Computation**  
> Amir K. Afshar

---

## Repository Contents

* **`run_mei_monte_carlo_audited.m`**  
  Self-contained MATLAB script implementing Algorithm 1 across three perturbation geometries—Trajectory-Orthogonal ($u_n^{\mathrm{traj}}$), Random-Orthogonal ($u_n^{\mathrm{orth}}$), and Isotropic Random ($u_n^{\mathrm{iso}}$)—over 24 logarithmically spaced perturbation amplitudes $\delta_0 \in [10^{-3}, 2.0]$ and ambient dimensions $m \in \{2, 3, 4, 7, 11, 15\}$ ($300$ Monte Carlo trials per grid point, $\theta_0 = 175^\circ$, $\sigma_v = 0.03$).
* **`fig_mc_sweep.png`** *(Figure 1 in manuscript)*  
  Four-panel rank-1/rank-2 spectral threshold sweep for $m = 3$, showing spectral effective rank $r_{\mathrm{eff}}(R_n^{\mathrm{inst}})$, scale-normalized secondary singular mode $\sigma_2/(\sigma_v\sqrt{m})$, penalized sustained-convergence steps, and the late-window MSE–speed tradeoff under noise-floor deadzone gating ($\tau_v = 1.25\sigma_v\sqrt{m}$).
* **`fig_dim_scaling.png`** *(Figure 2 in manuscript)*  
  Dimensional scaling across $m \in \{2, 3, 4, 7, 11, 15\}$, illustrating peak effective rank elevation, secondary-mode reference-crossing amplitude $\delta_{\mathrm{ref}}$, MSE-constrained Pareto speedup ($\mathrm{MSE} \le 1.15\,\mathrm{MSE}_{\mathrm{base}}$), and unconstrained transient acceleration.
* **`fig_signed_epsilon.png`** *(Supplementary Figure)*  
  Four-panel $m = 3$ Monte Carlo sweep contrasting positive ($+\epsilon_n$) and sign-reversed ($-\epsilon_n$) perturbations across all three geometries. While random geometries ($u_n^{\mathrm{orth}}$, $u_n^{\mathrm{iso}}$) are invariant to perturbation sign, trajectory-orthogonal perturbations exhibit strong directional asymmetry: forward-aligned $+\epsilon_n$ rapidly elevates $r_{\mathrm{eff}}$ and accelerates convergence (down to $\sim 9$ steps), whereas sign-reversed $-\epsilon_n$ opposes the tangent step and acts as a directional brake (increasing convergence steps while maintaining lower late-window MSE). *This is relevant for the next manuscript, and its inclusion here will be explained there and its respective repository.*

---

## Reproduction Instructions

1. **Requirements:** MATLAB (tested on R2022b and later; requires only base MATLAB functions, no external toolboxes).
2. **Run the Pipeline:** Open MATLAB, navigate to this repository folder, and run:
   ```matlab
   run_mei_monte_carlo_audited
   ```
3. **Deterministic Seeding:** The script initializes MATLAB's Mersenne Twister generator with fixed seeds (`rng(20270108, 'twister')` for target/noise generation and `rng(20270120, 'twister')` for common random-direction streams) to guarantee exact numerical reproducibility.
4. **Outputs:** Executing the script prints the complete **Table I** ($m = 3$ threshold summary) and **Table II** ($m = 2 \dots 15$ dimensional scaling summary) to the Command Window and exports `fig_mc_sweep.png`, `fig_dim_scaling.png`, and `fig_signed_epsilon.png` at 300 DPI.

---

## Verified Benchmark Summary

* **$m = 3$ Baseline ($\epsilon_n = 0$):** $40.23$ penalized sustained-convergence steps, late-window $\mathrm{MSE} = 5.205 \times 10^{-5}$.
* **$m = 3$ Trajectory-Orthogonal ($u_n^{\mathrm{traj}}$):** $\delta_{\mathrm{ref}} = 0.1755$, peak $r_{\mathrm{eff}} = 1.991$, Pareto speedup $= 44.2\%$ ($22.45$ steps within $1.15\,\mathrm{MSE}_{\mathrm{base}}$), best transient speedup $= 77.7\%$ ($8.97$ steps).
* **Dimensional Scaling ($m = 2$ to $15$):** $u_n^{\mathrm{traj}}$ achieves $34.1\%$ to $69.1\%$ MSE-constrained Pareto speedup across all tested dimensions.

---

## Citation

If you use this code or data in your research, please cite:

```bibtex
@article{afshar2026mei,
  author  = {Afshar, Amir K.},
  title   = {The Method of Extended Innovations: Perturbation-Regularized Rank-2 Matrix Residuals for Directional Gain Computation},
  year    = {2026},
  note    = {Code and data available at \(\url{https://doi.org}\)}
}
```
