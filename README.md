# oscillations-biorealistic-mouse-v1-model

Code for studying circuit and cell-type mechanisms of laminar oscillations in a biorealistic model of mouse primary visual cortex (V1).

Code associated with the study by Herrera et al. (2026), "Circuit and cell-type mechanisms of the spectrolaminar motif of cortical oscillations" (preprint).

The repository has two main folders: one builds, simulates and analyzes the V1
network, and the other trains its synaptic weights.

```
oscillations-biorealistic-mouse-v1-model/
├── biorealistic-mouse-v1-model/            # build the network, run simulations, analyze, make figures
└── biorealistic-mouse-v1-model-training/   # train the network weights with TensorFlow
```

## System requirements

### Operating systems

The code has been tested on:

- **Linux:** (Allen Institute HPC cluster and a Rocky Linux 8.8
  workstation): network building, simulations, analysis and training.
- **macOS:** macOS Tahoe 26.7.1 on an Apple M3 Pro (12 cores, 36 GB RAM):
  network building and simulations only.

### Software

Network building, simulations and analysis (`biorealistic-mouse-v1-model/`,
conda environment `osc-mouse-v1-model` from
[`environment.yml`](biorealistic-mouse-v1-model/environment.yml)):

| Package | Version in `environment.yml` | Also tested with |
|---|---|---|
| Python | 3.11 | |
| NEST simulator | 3.8 (paper simulations) | 3.6 (≥ 3.6 is required for `glif_psc_double_alpha`) |
| BMTK | 1.1.3 | 1.1.1 |
| Snakemake | 9.13.5 | 9.19 (the Snakefile needs Snakemake 9) |
| AllenSDK | 2.16.2 | |
| NumPy / SciPy / pandas | 1.23.5 / 1.10.1 / 1.5.3 | |

See `environment.yml` for the full list of dependencies.

Training (`biorealistic-mouse-v1-model-training/`, conda environment `tf214`
from [`environment.yml`](biorealistic-mouse-v1-model-training/environment.yml)):
TensorFlow 2.14.0 with CUDA 11.8 and cuDNN 8.9.7, tested on Python 3.9 and
3.11. These are the versions used to train the weights in the paper.

### Hardware

- **Demo and small networks:** a standard desktop or laptop is enough. No GPU is
  needed. The demo below uses about 1.5 GB of RAM.
- **Paper simulations** (`core` network, ~67 k neurons): run on the Allen
  Institute HPC cluster with SLURM. Each simulation job used 8 threads and 30 GB
  of RAM; the `full` network (~203 k neurons) uses 120 GB per job (see
  `memory_jobs()` in `make_filternet_jobs.py`). Building the `full` network
  needs hundreds of GB of RAM.
- **Training:** an NVIDIA GPU with CUDA. The paper's weights were trained on
  the Allen Institute HPC cluster on a single NVIDIA A100 GPU (40 GB) with Intel
  Xeon Gold 6330N processors. A 16 GB GPU (NVIDIA RTX A4000) can run training
  but does not have enough memory for the evaluation steps.

## Installation

```bash
git clone https://github.com/AllenInstitute/oscillations-biorealistic-mouse-v1-model.git
cd oscillations-biorealistic-mouse-v1-model/biorealistic-mouse-v1-model
conda env create -f environment.yml   # creates the osc-mouse-v1-model environment
conda activate osc-mouse-v1-model
```

Use [miniforge](https://github.com/conda-forge/miniforge) or any conda variant
with `conda-forge` as the primary channel. Creating the environment takes
about 5 minutes on a normal desktop computer with a broadband connection
(measured from an empty conda package cache on a Rocky Linux 8.8
workstation). The training environment is described in
[biorealistic-mouse-v1-model-training/README.md](biorealistic-mouse-v1-model-training/README.md).

## Demo

The demo builds the `tiny` network (50 µm radius, 1,141 V1 neurons, reduced
LGN) from the seed files in this repository and runs a 3 s PointNet (NEST)
simulation driven by LGN and background spikes. It needs no downloaded data,
but it needs an internet connection: the first build downloads cell metadata
and GLIF neuron models from the public
[Allen Cell Types Database](https://celltypes.brain-map.org).

```bash
cd biorealistic-mouse-v1-model
conda activate osc-mouse-v1-model
snakemake --cores 4 tiny/output_plain/spikes.h5
```

**Expected output.** Snakemake runs 17 steps and writes the `tiny/` folder
(~135 MB):

- `tiny/network/`: the network in SONATA format (`v1_nodes.h5`,
  `v1_v1_edges.h5`, `lgn_v1_edges.h5`, `bkg_v1_edges.h5` and their
  `*_types.csv` files).
- `tiny/filternet/spikes.h5` and `tiny/bkg/`: LGN and background input
  spikes.
- `tiny/output_plain/spikes.h5` (also `spikes.csv`): V1 spikes from the 3 s
  simulation. Expect about 10,000 spikes from ~950–975 of the 1,141 V1 neurons
(exact counts can vary slightly between NEST versions).

To check the result:

```bash
python -c "
import h5py, numpy as np
s = h5py.File('tiny/output_plain/spikes.h5')['spikes/v1']
print(len(s['timestamps']), 'spikes from', len(np.unique(s['node_ids'])), 'neurons')
"
```

**Run time.** About 4–7 minutes with 4 cores (measured on a Rocky Linux 8.8
workstation with NEST 3.8 and 3.6). Most of that time (~3–5 min, depending on
the connection) is spent downloading the cell metadata and GLIF models, and the
NEST simulation itself takes under 30 s. Delete
`tiny/` to run the demo again from scratch.

The same pipeline builds and simulates the paper's `core` network
(`snakemake core/output_checkpoint/spikes.h5`); see
[biorealistic-mouse-v1-model/README.md](biorealistic-mouse-v1-model/README.md).

## `biorealistic-mouse-v1-model/`

The V1 model (based on
[AllenInstitute/biorealistic-v1-model](https://github.com/AllenInstitute/biorealistic-v1-model))
and everything needed to reproduce the paper's simulations, analyses and figures:

- **Network building:** a Snakemake pipeline builds the baseline network (`core`)
  and the model variants (`core_<variant>`, e.g. `core_L6-as-L4`) in SONATA
  format from the cell-type and connectivity data in `base_props*/`.
- **Simulations:** scripts that generate SLURM job arrays and BMTK configs for
  the LGN (filternet) and V1 (PointNet/NEST) simulations: drifting gratings,
  contrasts, temporal frequencies, gray screen, natural scenes and movies, and
  optogenetic-like silencing of layers or inhibitory populations
  (`make_*jobs*.py`).
- **Analysis:** `analysis_*.py` scripts that compute laminar and cell-type MUA
  power spectra into each network's `metrics/` folder, plus the EMD analysis of
  L4 activity (`emd_analysis_comprehensive.py`).
- **Figures:** `fig*.ipynb` notebooks that generate the manuscript figures into
  `paper_figs/`.

Use the `osc-mouse-v1-model` conda environment (`environment.yml`). See
[biorealistic-mouse-v1-model/README.md](biorealistic-mouse-v1-model/README.md)
for installation, network building, simulations and the analysis-to-figure map,
and [README_V1_model.md](biorealistic-mouse-v1-model/README_V1_model.md) for
the original model description.

## `biorealistic-mouse-v1-model-training/`

A TensorFlow implementation of the same V1 network with GLIF neurons and
double-alpha synapses (based on
[JavierGalvan9/V1_GLIF_model](https://github.com/JavierGalvan9/V1_GLIF_model)).
It is used to train the recurrent and background weights
so the network matches experimental firing rates and orientation/direction
selectivity (Neuropixels data):

- `parallel_training_testing*.py` and `multi_training*.py` run the training;
  `--data_dir GLIF_network_<variant>` selects the network and
  `--synaptic_data_dir synaptic_data_<variant>` its synaptic basis data.
- `v1_model_utils/checkpoint_to_edges.py` writes the trained weights back into
  SONATA edge files.
- `osi_dsi_estimator.py` and `osi_dsi_analysis.ipynb` evaluate the trained
  model's tuning.

Use the `tf214` conda environment (`biorealistic-mouse-v1-model-training/environment.yml`).
See [biorealistic-mouse-v1-model-training/README.md](biorealistic-mouse-v1-model-training/README.md)
for details.

## How the two folders connect

1. Build a network in `biorealistic-mouse-v1-model/` (`core` or `core_<variant>`).
2. Copy it into the training folder:
   `biorealistic-mouse-v1-model-training/copy_glif_network.sh` (`core/network` →
   `GLIF_network`, `core_<variant>/network` → `GLIF_network_<variant>`).
3. Train the weights in `biorealistic-mouse-v1-model-training/` and convert the checkpoint
   to edge files with `checkpoint_to_edges.py`.
4. Copy the trained edge files back:
   `biorealistic-mouse-v1-model-training/copy_checkpoint_weights.sh` (→
   `core*/network/*_checkpoint.h5`).
5. Run the simulations, analyses and figure notebooks in
   `biorealistic-mouse-v1-model/` with the trained (`checkpoint`) weights, which
   were used for all the paper's analyses.

## Data

Large outputs (networks, simulation results, metrics, training checkpoints) are
not tracked in git; each folder's `.gitignore` lists them. The networks,
simulation results, metrics and training checkpoints used for the paper can be
accessed and downloaded from
[Dropbox](https://www.dropbox.com/scl/fo/xzcmw1tnkh1kv3kvo4ma4/AAZv3zGDzned--6RMw8bSQQ?rlkey=tr4gkoy6lomha00qiqjrgmrra&st=5ekwfoer&dl=0).
To run the analyses or figure notebooks, copy the downloaded folders into
`biorealistic-mouse-v1-model/`.

## Main contributors

* Beatriz Herrera
* Shinya Ito
* Javier Galvan
* Darrell Haufler
* Kael Dai

## License

This project is licensed under the BSD 3-Clause License (Copyright (c) 2026,
Allen Institute). See the [LICENSE](LICENSE) file for details.
