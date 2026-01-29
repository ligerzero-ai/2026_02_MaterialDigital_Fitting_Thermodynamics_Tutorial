# Materials Digital Workflows: Potential Fitting & Thermodynamics

Automated workflows for fitting machine learning interatomic potentials and calculating thermodynamic properties (melting temperature, phase diagrams).

## Overview

This repository provides a streamlined workflow for:
1. **Fitting Machine Learning Potentials** - Using Atomic Cluster Expansion (ACE) with pacemaker
2. **Thermodynamic Calculations** - Melting temperature and phase diagrams using calphy and Landau

**Assumption:** DFT training data has already been generated (provided in `data/mgca.pckl.tgz`).

## Contents

```
├── 01_fitting.ipynb           # Potential fitting notebook
├── 02_thermodynamics.ipynb    # Melting temperature & phase diagrams
├── data/
│   ├── mgca.pckl.tgz          # Mg-Ca DFT dataset
│   └── MgCaFreeEnergies.pckl.gz
├── potentials/                 # Pre-fitted potentials
├── pyiron_nodes/              # Custom workflow nodes
├── calphy-fe1/                # Free energy workflow
├── calphy-tm1/                # Melting temperature workflow
├── landau-MgCa/               # Mg-Ca phase diagram workflow
├── landau-toy/                # Toy phase diagram example
└── img/                       # Documentation images
```

## Installation

```bash
conda env create -f environment.yaml
conda activate mdw-fitting-thermo
```

## Usage

### 1. Fit an Interatomic Potential

Open `01_fitting.ipynb` to:
- Load and visualize the DFT dataset
- Configure ACE potential parameters
- Run linear fitting
- Save the fitted potential

### 2. Calculate Thermodynamic Properties

Open `02_thermodynamics.ipynb` to:
- Calculate free energy as a function of temperature
- Determine melting temperature from solid/liquid free energy crossover
- Construct binary phase diagrams using Landau theory

## Key Software

- [pyiron](https://pyiron.org/) - Integrated materials science environment
- [pacemaker](https://pacemaker.readthedocs.io/) - ACE potential fitting
- [calphy](https://calphy.org) - Automated free energy calculations
- [landau](https://github.com/eisenforschung/landau) - Phase diagram construction
- [LAMMPS](https://www.lammps.org/) - Molecular dynamics simulations

## References

- [Lysogorskiy, Y. et al. npj Comput Mater 7, 97 (2021)](http://www.nature.com/articles/s41524-021-00559-9) - ACE implementation
- [Menon, S. et al. npj Comput Mater 10, 261 (2024)](https://www.nature.com/articles/s41524-024-01441-0) - Phase diagrams with ML potentials
- [Menon, S. et al. Phys. Rev. Materials 5, 103801 (2021)](https://link.aps.org/doi/10.1103/PhysRevMaterials.5.103801) - Automated free-energy calculation

## Based On

This repository is derived from the [DPG Tutorial 2025](https://github.com/pyiron-workshop/DPG-tutorial-2025): "Automated Workflows and Machine Learning for Materials Science Simulations"

## License

See the original tutorial repository for license information.
