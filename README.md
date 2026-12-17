# Supplementary code & data - Divergence of detachment forces in the finite Voronoi model

<a href="https://doi.org/10.1039/D6SM00409A"><img src="/.github/cover_d6sm90203k.png" height="250" alt="Cover" align="right"></a>

[![Soft Matter](https://img.shields.io/badge/DOI-10.1039%2FD6SM00409A-blue)](https://doi.org/10.1039/D6SM00409A)
[![arXiv:2604.15481](https://img.shields.io/badge/arXiv-2604.15481-grey.svg?colorB=a42c25&logo=arxiv)](https://doi.org/10.48550/arXiv.2604.15481)
[![CI](https://github.com/wwang721/detachment-forces-reproduce/actions/workflows/ci.yml/badge.svg)](https://github.com/wwang721/detachment-forces-reproduce/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/wwang721/detachment-forces-reproduce)](https://github.com/wwang721/detachment-forces-reproduce/blob/main/LICENSE)

These are the code and data required to reproduce the results in the paper:

<a href="https://doi.org/10.1039/D6SM00409A"><img src="/.github/cover.svg" height="22" alt="Cover Article"></a>
- ***Divergence of detachment forces in the finite Voronoi model***, Wei Wang (汪巍) and Brian A. Camley, [Soft Matter **22**, 8097 (2026)](https://doi.org/10.1039/D6SM00409A).

Preprint version available on **arXiv**: [arXiv:2604.15481](https://doi.org/10.48550/arXiv.2604.15481).


## Requirements

The code was run with **Python 3.11.11** and the following packages:

| Package    | Version  | Usage                                                                        |
| :--------- | :------: | :--------------------------------------------------------------------------- |
| numpy      | 2.1.3    | Numerical computations                                                       |
| matplotlib | 3.10.0   | Plotting and visualization                                                   |
| scipy      | 1.15.3   | Miscellaneous scientific functions                                           |
| pyafv      | >=0.4.18 | Core package; see the [GitHub repository](https://github.com/wwang721/pyafv) |
| tqdm       | 4.67.1   | Progress bars during calculations                                            |
| mpi4py     | 4.0.3    | Parallel processing using MPI                                                |
| lifelines  | 0.30.0   | Survival analysis                                                            |

You can install all dependencies by running `pip install -r requirements.txt`.

> [!TIP]
> On some HPC clusters, global Python path can contaminate the runtime environment. You may need to clear it explicitly by prefixing the `pip` command with `PYTHONPATH=""` or by running `unset PYTHONPATH`.

🐳 We also provide a containerized installation via **Docker** and **Singularity** (for HPC). See [CONTAINERS.md](/.github/CONTAINERS.md) for detailed instructions.


## Usage

### Figure 1

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pyafv/assets/blob/main/jupyter/custom_plot.ipynb)

Figure 1 is the plotting example given by the `pyafv` [documentation](https://pyafv.readthedocs.io/latest/examples.html#custom-plotting); click the badge above to run the notebook directly on **Google Colab**.


### Figure 2

Run [time_step/main.py](/time_step/main.py) (modify the time step $\Delta t$ in line 7) to generate simulation snapshots saved in the [time_step/frames](/time_step/frames/) directory.

Submit the job to the HPC cluster using [time_step/run.slurm](/time_step/run.slurm) to run [time_step/scan_dt.py](/time_step/scan_dt.py) with two values of $\delta$ ($0$ and $0.45$). The simulation outputs are saved in [time_step/data](/time_step/data). Panels (b) and (c) are then produced by executing [time_step/analysis/KMF_survival.py](/time_step/analysis/KMF_survival.py) and [time_step/analysis/median.py](/time_step/analysis/median.py).


### Figure 4

To compare the theory with the simulation results shown in panel (a), run [truncation/comparison.py](/truncation/comparison.py). To compute the detachment forces in the finite Voronoi model with fixed $\ell=1$ and $\delta=0.45$ [panel (b)], run [truncation/detachment_forces_fix_ell.py](/truncation/detachment_forces_fix_ell.py).


### Figure 5

To generate the $P_0$—Λ phase digram for the steady-state $\ell_0$, run [truncation/plot_l0.py](/truncation/plot_l0.py).


### Figure 6

Run [calibration/main.py](/calibration/main.py) to execute the simulation and generate snapshots of a cell doublet subjected to external force dipoles in the deformable polygon (DP) model.

To sweep the $P_0$—Λ parameter plane for detachment forces in DP model, submit [calibration/run.slurm](/calibration/run.slurm), which executes [calibration/dp_detach.py](/calibration/dp_detach.py). The results are saved to [calibration/detachment_forces_DP.npy](/calibration/detachment_forces_DP.npy). Then run [calibration/plot.py](/calibration/plot.py) to generate panel (b).

> [!NOTE]
> The `auto_calibrate` method used in [calibration/dp_detach.py](/calibration/dp_detach.py) also returns the steady-state cell radius $\ell_0$ and the target $\delta$ value that matches the detachment forces between the deformable polygon (DP) and finite Voronoi (FV) models; these quantities can also be saved and reused if needed.

To compute the detachment forces in the finite Voronoi model with cell radius set to its optimal value $\ell=\ell_0$ and $\delta=0.45$ [panel (c)], run [truncation/detachment_forces.py](/truncation/detachment_forces.py).

As shown in panel (d), to plot the detachment forces along the path $\Lambda=\lambda^{(n)}+2K_P P_0$ in the previous phase diagrams, run [calibration/vary_lambda_c.py](/calibration/vary_lambda_c.py).


### Figure 7

The directory [calibration/fix_delta](/calibration/fix_delta/) contains the scripts for the fixed-delta calibration with $\delta=0.45$. The scripts [force_dist_P0_4.8.py](/calibration/fix_delta/force_dist_P0_4.8.py) and [force_dist_P0_6.py](/calibration/fix_delta/force_dist_P0_6.py) generate the constitutive relations for $P_0=4.8$ and $P_0=6$, respectively [panels (a) and (b)].

The directory [calibration/match_fdetach](/calibration/match_fdetach/) contains scripts for the calibration in which the detachment forces are matched between the FV and DP models. The scripts [force_dist_P0_4.8.py](/calibration/match_fdetach/force_dist_P0_4.8.py) and [force_dist_P0_6.py](/calibration/match_fdetach/force_dist_P0_6.py) generate the constitutive relations for $P_0=4.8$ and $P_0=6$, respectively [panels (c) and (d)].


### Figure 8

The scripts used to generate the two phase diagrams ($\ell=1,~\delta=0$) in the first column [panels (a) and (e)] are located in the directory [calibration/ell_0](/calibration/ell_0/). Two separate jobs should be submitted using [run.slurm](/calibration/ell_0/run.slurm) to execute [scan_P0_Lambda.py](/calibration/ell_0/scan_P0_Lambda.py) and [scan_P0_v0.py](/calibration/ell_0/scan_P0_v0.py), respectively. After the simulations complete, the phase diagrams can be generated by running [plot_P0_Lambda.py](/calibration/ell_0/plot_P0_Lambda.py) and [plot_P0_v0.py](/calibration/ell_0/plot_P0_v0.py), which read the output data saved in [data](/calibration/ell_0/data/).

The scripts used to generate the two phase diagrams ($\ell=\ell_0,~\delta=0$) in the second column [panels (b) and (f)] are located in the directory [calibration/ell_1](/calibration/ell_1/) and are organized in the same manner as those in [calibration/ell_0](/calibration/ell_0/).

The scripts used to generate the two phase diagrams (Strategy 1: $\ell=\ell_0,~\delta=0.45$) in the third column [panels (c) and (g)] are located in the directory [calibration/fix_delta/phase_diagrams](/calibration/fix_delta/phase_diagrams/) and are organized in the same manner.

The scripts used to generate the two phase diagrams (Strategy 2: $\ell=\ell_0$, with $\delta$ varied to match the DP detachment forces) in the last column [panels (d) and (h)] are located in [calibration/match_fdetach/phase_diagrams](/calibration/match_fdetach/phase_diagrams/) and are organized in the same manner.


### Other figures

The remaining figures are either purely theoretical or minor variants/extensions of those described above and can be generated following analogous procedures.


## More information

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24403749.svg)](https://doi.org/10.5281/zenodo.24403749)

- This repository is also archived and cross-listed on [Zenodo](https://doi.org/10.5281/zenodo.24403749).
- The authors acknowledge support from the National Institutes of Health (NIH) Grant No. R35GM142847.
- This work was carried out at the Advanced Research Computing at Hopkins (ARCH) core facility, which is supported by the National Science Foundation (NSF) Grant No. OAC1920103.


## License

This project is licensed under the [BSD 3-Clause License](/LICENSE), which essentially means you have the freedom to use, modify, and distribute this code for almost any purpose, including commercial use, as long as you include the license, provide attribution, and do not use the contributors’ names to promote derived products without permission.
