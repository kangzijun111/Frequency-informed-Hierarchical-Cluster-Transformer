# FHCT

![Code status](https://img.shields.io/badge/Code-Coming--Soon-blue.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

> **Frequency-informed Hierarchical Node Clustering for Traffic Forecasting**

This repository accompanies the paper on the **Frequency-informed Hierarchical Cluster Transformer (FHCT)**, a PyTorch method for sensor-level traffic forecasting.

## Method

Geographic partitioning can place distant sensors with similar recurring traffic patterns in separate patches. FHCT forms fixed clusters from training-period spectral amplitudes and traffic statistics, together with sensor coordinates. Both forecasting pathways use this partition.

- **Trend-oriented pathway.** Cluster-based Patch Attention (CPA) processes the original input through attention within and across patches.
- **Residual-oriented pathway.** Residual Encoding combines the thresholded residual with a spectrally gated reconstruction. Hierarchical Cluster-token Interaction (HCI) aggregates information within clusters, exchanges context across cluster tokens, and returns it to the sensor representations.
- **Global Gated Fusion (GGF).** A learned scalar gate combines the two representations for sensor-level prediction.

## Release Status

The PyTorch code is being prepared for public release. The release roadmap includes the model implementation, training configurations, dependencies, and dataset preparation instructions.

## Datasets

The paper evaluates FHCT on six traffic forecasting benchmarks.

| Task | Benchmarks |
| --- | --- |
| Traffic flow | PEMS03, PEMS04, PEMS07, PEMS08 |
| Traffic speed | METR-LA, PEMS-BAY |

Each dataset configuration specifies paths for the traffic data, sensor metadata, and adjacency file. Keep sensor metadata in the same node order as the traffic data.

## Usage Preview

After release, run the following commands from the directory containing `main.py`, `requirements.txt`, and `config/`. Prepare the dataset files at the paths in `config/PEMS04.conf` before training.

```bash
python -m pip install -r requirements.txt tqdm
mkdir -p cpt log
python main.py --config config/PEMS04.conf
```

The training entry point saves the checkpoint selected by validation mean absolute error.

