# TorqueClustering

A Python implementation of the Torque Clustering algorithm described in the paper by Jie Yang and Chin-Teng Lin, “Autonomous clustering by fast find of mass and distance peaks” published in IEEE Transactions on Pattern Analysis and Machine Intelligence (2025). 

## Overview

TorqueClustering is clustering algorithm that uses physical analogies to identify clusters in data. It works by:
1. Computing pairwise distances between data points
2. Analyzing the "torque" between points to identify natural cluster boundaries
3. Automatically determining the optimal number of clusters
4. Robust to noise and outliers 

## Features

- Automatic determination of cluster numbers
- Robust handling of various data shapes and distributions
- Noise detection capabilities
- Optional iterational cluster visualization 
- **Usage style and API are the same as in Scikit-learn clustering**

## Installation

```bash
git clone https://github.com/foxyj13/TorqueClustering.git
cd torqueclustering
pip install -r requirements.txt
```

## Dependencies

- Python >= 3.10
- NumPy
- SciPy
- Matplotlib
- networkx

## Quick Start

```python
from sklearn.metrics import adjusted_rand_score

from torqueclustering.torqueclustering import TorqueClustering

# Load data
in_data = loadmat('data1.mat')

data = in_data[:, 0:-1]
ref_labels = in_data[:, 2]

# Clustering process
torque_clust = TorqueClustering(
    noise_in_data=True, 
    verbose=True, verbosedir="."
    )
pred_labels = torque_clust.fit_predict(data)

# Use standard scikit-learn metric ARI
torque_ari = adjusted_rand_score(ref_labels.tolist(), pred_labels.tolist())
print(f"Adjusted Rand Index (TorqueClust): {torque_ari:.4f}")
```

## License

This project is licensed under the terms of the LICENSE.txt file.

## References

This implementation is based on the original paper only and written from scratch. 

### Original paper and data 
Jie Yang and Chin-Teng Lin (2025) “Autonomous clustering by fast find of mass and distance peaks” IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI), DOI: 10.1109/TPAMI.2025.3535743

https://github.com/JieYangBruce/TorqueClustering.git

## Citation

If you use this code in your research, please cite it and the original paper:

```bibtex
@software{torqueclustering,
    title = {TorqueClustering: Python Implementation of Torque Clustering},
    author = {Yuliya Martynova},
    year = {2026},
    url = {https://github.com/foxyj13/TorqueClustering.git}
}

@article{yang2025autonomous,
    title={Autonomous clustering by fast find of mass and distance peaks},
    author={Yang, Jie and Lin, Chin-Teng},
    journal={IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)},
    year={2025}
}
```

## Contact

For questions and support, please open an issue on the GitHub repository.

