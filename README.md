# light-scalar-complementary-regions
Visualizing complementary exclusion regions for light scalars by combining Planck 2018 MCMC cosmological constraints with DEMO-class fusion reactor blanket sensitivity bounds.

# Complementary Exclusion Regions for Light Scalars

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21100433.svg)](https://doi.org/10.5281/zenodo.21100433)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📊 Combined Parameter Space Plot
<img width="2958" height="2085" alt="fig5_combined_exclusion" src="https://github.com/user-attachments/assets/8db24dfd-211e-428c-8507-9969ac1ba5a0" />

This repository contains the Python analysis pipeline to compute and visualize complementary exclusion regions for light scalar particles across the mass-coupling parameter space $(m_\phi, g_\phi)$. 

It integrates cosmological bounds derived from Planck 2018 $N_{\text{eff}}$ Markov Chain Monte Carlo (MCMC) chains alongside sensitivity projections from DEMO-class fusion reactor blankets (WCLL/WCCB designs).

##  Physics Overview

The code evaluates the parameter space where a light scalar $\phi$ could potentially exist by overlaying seven experimental and observational constraints:
1. **Cosmological $N_{\text{eff}}$ Bounds:** Extracted directly from Planck 2018 MCMC chain chains.
2. **Fusion Reactor Projections:** Sensitivity bounds derived from neutron-flux assumptions and tritium breeding blanket interactions (DEMO / ITER parameters).
3. **Complementary Region Extraction:** Identifies unconstrained parameter spaces where new physics/light scalars remain viable.

## Quick Start
1. Download or open the `.ipynb` notebook file in **Google Colab** or **Jupyter Notebook**.
2. Run the notebook cells sequentially to load the datasets and regenerate the exclusion plots.
### Prerequisites
- Python 3.9+
- Jupyter Notebook or Google Colab

## Citation and Research Paper
- If you use this code or parameter space data in your research, please cite our open-access Zenodo preprint:
  https://doi.org/10.5281/zenodo.21100433](https://doi.org/10.5281/zenodo.21100433)}
## Pull requests:
- Pull requests are welcome! If you would like to insert custom experimental curves or extend the mass-coupling sensitivity range, feel free to open an issue or submit a PR.
