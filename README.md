# MontePython analysis configurations

One `log.param` per dataset combination, as written by MontePython at the start of each run:

| File | Likelihoods | Status |
|---|---|---|
| `DESY5_log.param` | DESY5 + bao_desi_DR2 + bbn_prior + cosmic_clocks_2016 | included |
| `PP_log.param` | PP + bao_desi_DR2 + bbn_prior + cosmic_clocks_2016 | **[to be added]** |
| `PPS_log.param` | PPS + bao_desi_DR2 + bbn_prior + cosmic_clocks_2016 | **[to be added]** |
| `Union3_log.param` | Union3 + bao_desi_DR2 + bbn_prior + cosmic_clocks_2016 | **[to be added]** |

Parameters (all combinations): `omega_b` (stored as 100 omega_b), `omega_cdm`, `H0` in [40, 80], `p1` = b in [0, 1.8],
nuisance `M`; derived `Omega_m`, `q`, `j`, `age`, `rs_d`. **Data paths:** Update all data directory paths in the
MontePython parameter files according to your local
installation. For example, replace `/path/to/your/data/`
with the directory containing your observational datasets.

**About the derived `q` and `j` in the raw chains.** In the original runs they come from finite differences of
`Hubble(z)` inside `classy.pyx` (step dz = 1e-5), which is not accurate enough for `j` (and `s` was therefore not
computed: the `s` line is commented out). These columns are **superseded**: `cosmography/make_exact_chains.py`
replaces them by the exact values and adds `s`. All results in the paper use the exact values.

Likelihood-specific settings are in the `log.param` files; the statistics (shortest 68 % intervals, boundary
limits) are produced by the scripts in `../cosmography/`.
