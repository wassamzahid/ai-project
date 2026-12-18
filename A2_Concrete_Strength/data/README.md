# Task A2 Dataset: Concrete Compressive Strength

- **Source:** UCI Machine Learning Repository (ID 165)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Citation:** I.-C. Yeh, "Modeling of strength of high-performance concrete using artificial neural networks," *Cement and Concrete Research*, vol. 28, no. 12, pp. 1797–1808, 1998.

## How to Download
```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```
Or download `Concrete_Data.xls` directly from the UCI link above and place it in this `data/` folder.
