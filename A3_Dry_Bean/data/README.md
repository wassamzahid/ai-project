# Task A3 Dataset: Dry Bean Dataset

- **Source:** UCI Machine Learning Repository (ID 602)
- **URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **Citation:** M. Koklu and I. A. Ozkan, "Multiclass classification of dry beans using computer vision and machine learning techniques," *Computers and Electronics in Agriculture*, vol. 174, 105507, 2020.

## How to Download
```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features
y = dry_bean.data.targets
```
Or download `DryBeanDataset.zip` from the UCI link above and extract into `data/`.
