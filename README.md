# CP2K RI-RS d_lP: rank groups, screening and work per rank

Inputs, outputs and scripts for two CP2K pull requests on the analytic RI-RS three-centre quantity d_lP
(`src/ri_rs/ri_rs_kp_compute_d_lP_analytic.F`).

- `pr1_row_screening/`: every grid row is screened on its own, so the results no longer depend on the rank-group size G.
- `pr2_ri_atoms/`: the RI atoms are split over the ranks of a rank group (added with the second pull request).

## pr1_row_screening

`si_layout/`: regtest `QS/regtest-kp-hfx-ri-rs/02_RIRS_PBE0_Si_UKS_GAPW_forces_stress.inp` (`si_eps1e-2.inp`) and the
same input with `EPS_FILTER 1.0E-4` (`si_eps1e-4.inp`), 4 MPI ranks x 2 OpenMP threads, Noctua 2. The rank-group size G
was forced with `forced_group_size_test.patch` (environment variable `CP2K_DLP_GROUP_SIZE`; test only, not part of
the pull requests). `master_*` = current CP2K master, `pr_*` = this pull request.

| EPS_FILTER | code | G | total energy (Ha) | stress xx (bar) |
|---|---|---|---|---|
| 1e-2 | current master | 1 | -7.827075742997 | -856.6103 |
| 1e-2 | current master | 2 | -7.827075733220 | -856.6181 |
| 1e-2 | current master | 4 | -7.827075727191 | -856.6351 |
| 1e-2 | pull request | 1 | -7.827075703250 | -856.7082 |
| 1e-2 | pull request | 2 | -7.827075703250 | -856.7082 |
| 1e-2 | pull request | 4 | -7.827075703250 | -856.7082 |
| 1e-4 | current master | 1 | -7.827085670087 | -932.1759 |
| 1e-4 | current master | 4 | -7.827085669689 | -932.1765 |
| 1e-4 | pull request | 1 | -7.827085669368 | -932.1774 |
| 1e-4 | pull request | 2 | -7.827085669368 | -932.1774 |
| 1e-4 | pull request | 4 | -7.827085669368 | -932.1774 |
| 1e-8 | current master | 1, 4 | -7.827085598148 | -931.2070 |
| 1e-8 | pull request | 1, 4 | -7.827085598148 | -931.2070 |

`rbcl_timing/`: run time of d_lP, RbCl (rock salt) with the QZ basis for RPA (`BASIS_QZ_RPA`), G₀W₀, `11x11x11` k-points,
12 MPI ranks x 1 thread, G = 1, both runs at the same time on one Noctua 2 login node: current master 575.8 s, pull
request 609.6 s ("d_lP completed analytic integration"). The SCF restart file (`RESTART.kp`) is not included.

## `pr2_ri_atoms/`: RI atoms split over the ranks of a rank group (second commit)

G₀W₀ with the QZ basis for RPA, Al₂O₃ (R-3c) and Si₃N₄ (P6₃/m), Otus, 2 nodes, 48 MPI ranks x 8 threads, G = 6 in all
runs (same memory per rank). Each run stops after 3 % of the unique d_lP blocks (test-only stop, not in the pull request).
The current master prints the time of rank 0 (all ranks of a group do the same blocks); the other runs print the time of
every rank (`d_lP RANKTIME`) and of the slowest rank. The SCF restart files (`RESTART.kp`) are not included.

| System | current master | split by number of RI functions (earlier version, not in the pull request) | pull request (atom parts picked) |
|---|---|---|---|
| Si₃N₄ | 1369.6 s | 1540.3 s | 1252.5 s (2), ranks 1166.7-1252.5 s |
| Al₂O₃ | 2955.2 s | 2641.6 s | 3045.2 s (1), ranks 2741.8-3045.2 s |

Folders: `<system>_master`, `<system>_split_by_ri_function_count`, `<system>_this_pull_request`.
Correctness: all RI-RS regtests pass; regtest `QS/regtest-kp-hfx-ri-rs/02_RIRS_PBE0_Si_UKS_GAPW_forces_stress.inp`
(4 MPI ranks) gives E = -7.827075703250 Ha for every forced combination of G and atom parts tested
(G = 1, 4 with one atom part; G = 2, 4 with two atom parts).

`pr1_row_screening/row_mask_timing/`: the per-row screening with a copy of the shell norms (`shell_norms.out`, first
version of the pull request) and with one bit per shell pair and row (`row_bit_mask.out`, suggestion of the review),
RbCl as in `rbcl_timing/`, 16 MPI ranks x 1 thread, both runs at the same time on one Noctua 2 login node: block loop
308.0 s and 304.9 s, same energy.
