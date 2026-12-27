# Analysis of Experimental MEA Neural Recordings

**Name:** Farhan Jaffar Khan  

## Overview
This project analyses experimental neural spike data recorded with 60-electrode microelectrode arrays (MEA). It examines electrode activity, bursting and network synchronisation, and tests whether network bursts can be predicted from preceding activity.

## Dataset
- **Source:** MEA recordings dataset, University of Trento
- **DOI:** https://doi.org/10.5281/zenodo.14363732
- **File used:** `Pre_processed_MEA_data.zip` (12.1 MB), containing detected spike times
- **License:** CC BY-NC 4.0 (attribution required, non-commercial use only)

The 35.9 GB raw voltage archive and the simulated data are not used.

## Features
- Dataset download with checksum verification
- Electrode-wise firing rate and ISI analysis
- Spike-train raster plots and population activity
- Electrode burst and network burst detection
- Synchronisation using the Spike Time Tiling Coefficient (STTC)
- Statistical testing with Wilcoxon tests and Holm correction
- Burst-onset prediction using Logistic Regression and Random Forest
- Exploratory electrode clustering using K-means and PCA

## Requirements
Python 3 with:

```bash
pip install numpy pandas matplotlib scipy scikit-learn jupyter
```

## How to Run
**Google Colab:** upload `MEA_Analysis_SP24-BAI-016.ipynb` and select **Runtime → Run all**.

**Local Jupyter:**

```bash
jupyter notebook MEA_Analysis_SP24-BAI-016.ipynb
```

Then run all cells. An internet connection is needed for the first download. If it fails, download the zip from the dataset page and place it beside the notebook.

## Output
Figures, CSV tables and run information are saved in the `results/` folder.

## Limitations
- Spike detection was performed by the dataset authors and is not re-checked.
- No spike sorting is applied, so one electrode may record several neurons.
- Results depend on the chosen activity and burst thresholds.
- Burst prediction is tested within each recording, not on unseen cultures.

## References
1. Auslender, I. (2024). *MEA recordings dataset* (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.14363732
2. Auslender, I., Letti, G., Heydari, Y., Zaccaria, C., & Pavesi, L. (2024). Decoding neuronal networks: A Reservoir Computing approach for predicting connectivity and functionality. *Neural Networks*. https://doi.org/10.1016/j.neunet.2024.107058
3. Cutts, C. S., & Eglen, S. J. (2014). Detecting pairwise correlations in spike trains. *Journal of Neuroscience*, 34(43), 14288–14303.# MEA_Analysis