# Clustering & Dimensionality Reduction Project

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/) 
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)](https://jupyter.org/)

## Project Overview
This project explores various clustering and dimensionality reduction techniques using the famous Iris dataset. The analysis includes K-Means clustering with the Elbow Method, Principal Component Analysis (PCA), Hierarchical Clustering, and DBSCAN. The goal is to understand the underlying structure of the Iris dataset and compare different clustering approaches.

## Dataset Index

### Feature Descriptions
| Feature | Description | Unit | Data Type | Range |
|---------|-------------|------|-----------|-------|
| Sepal Length | Length of the sepal | cm | Float | 4.3 - 7.9 |
| Sepal Width | Width of the sepal | cm | Float | 2.0 - 4.4 |
| Petal Length | Length of the petal | cm | Float | 1.0 - 6.9 |
| Petal Width | Width of the petal | cm | Float | 0.1 - 2.5 |

### Target Classes
| Class | Samples | Description |
|-------|---------|-------------|
| Setosa | 50 | First species |
| Versicolor | 50 | Second species |
| Virginica | 50 | Third species |

### Statistical Summary
| Statistic | Sepal Length | Sepal Width | Petal Length | Petal Width |
|-----------|--------------|-------------|--------------|-------------|
| Mean | 5.84 | 3.06 | 3.76 | 1.20 |
| Std Dev | 0.83 | 0.44 | 1.77 | 0.76 |
| Min | 4.30 | 2.00 | 1.00 | 0.10 |
| 25% | 5.10 | 2.80 | 1.60 | 0.30 |
| 50% | 5.80 | 3.00 | 4.35 | 1.30 |
| 75% | 6.40 | 3.30 | 5.10 | 1.80 |
| Max | 7.90 | 4.40 | 6.90 | 2.50 |

## Dataset Explanation
### Iris Dataset
- **Source**: Scikit-learn's built-in dataset
- **Samples**: 150
- **Features**: 4 (all in centimeters)
  - Sepal length
  - Sepal width
  - Petal length
  - Petal width
- **Target Classes**: 3 (Setosa, Versicolor, Virginica)

### Feature Analysis
- **Highest Variance**: Petal length (3.12)
- **Most Correlated Pair**: Petal length & Petal width (0.96)
- **Feature with Largest Mean Difference**: Sepal length & Petal width (4.64)

## Methodology

### 1. K-Means Clustering with Elbow Method
- Applied StandardScaler for feature scaling
- Used Elbow Method to determine optimal K
- Evaluated with Silhouette Score
- Visualized clusters in 2D and 3D

### 2. Principal Component Analysis (PCA)
- Reduced dimensions to 2 principal components
- PC1 explains 73.0% of variance
- PC2 explains 22.9% of variance
- Total explained variance: 95.9%

### 3. Hierarchical Clustering
- Used Ward's linkage method
- Created dendrogram for cluster visualization
- Compared with K-Means results

### 4. DBSCAN
- Automated parameter selection
- Identified noise points
- Compared with K-Means clustering

## Results & Observations

### K-Means Clustering
- **Optimal K**: 2 (based on Silhouette Score: 0.582)
- **Cluster Distribution**:
  - Cluster 0: 100 samples
  - Cluster 1: 50 samples
- **Adjusted Rand Index (ARI) vs True Labels**: 0.568 (Moderate agreement)

### PCA Analysis
- First two principal components capture 95.9% of total variance
- Clear separation between species in PC space
- ARI for PCA-reduced clustering: 0.620 (same as original data)

### Hierarchical Clustering
- Estimated clusters from dendrogram: 13
- ARI vs True Labels: 0.287 (Low agreement)
- ARI vs K-Means: 0.622 (Moderate agreement)

### DBSCAN
- Parameters: eps=0.48, min_samples=8
- Clusters found: 3
- Noise points: 64
- ARI vs True Labels (excluding noise): 0.949 (Good agreement)
- ARI vs K-Means (excluding noise): 0.974 (Good agreement)

## Key Findings

1. **Feature Importance**:
   - Petal measurements (length & width) show higher variance and better class separation
   - Strong correlation (0.96) between petal length and width

2. **Clustering Performance**:
   - DBSCAN showed the best performance in identifying true clusters (ARI: 0.949)
   - K-Means and PCA-reduced clustering showed moderate agreement with true labels
   - Hierarchical clustering had the lowest agreement with true labels in this analysis

3. **Dimensionality Reduction**:
   - PCA effectively reduced dimensions while preserving 95.9% of variance
   - First principal component is most important (73.0% variance)

## File Structure
```
Clustering-and-Dimensionality-Reduction/
│
├── notebook.ipynb       # Jupyter notebook
├── requirements.txt     # Python dependencies
├── License.txt          # License file
└── README.md            # This file
```

## Installation Guide

1. **Prerequisites**:
   - Python 3.7 or higher
   - pip (Python package installer)

2. **Setup**:
   ```bash
   # Clone the repository
   git clone <https://github.com/Rezaul33/Clustering-and-Dimensionality-Reduction>
   cd Clustering-and-Dimensionality-Reduction

   # Create and activate virtual environment (recommended)
   python -m venv venv
   source venv/bin/activate  # On Windows: .\venv\Scripts\activate

   # Install dependencies
   pip install -r requirements.txt
   ```

3. **Running the Notebook**:
   ```bash
   jupyter notebook notebook.ipynb
   ```

## Dependencies
- numpy>=1.21.0
- pandas>=1.3.0
- matplotlib>=3.4.0
- seaborn>=0.11.0
- scikit-learn>=1.0.0
- scipy>=1.7.0
- jupyter>=1.0.0

## Conclusion
This project demonstrates various clustering techniques on the Iris dataset. DBSCAN showed the best performance in identifying the natural clusters, while K-Means provided a good balance between performance and simplicity. The analysis also highlights the effectiveness of PCA in reducing dimensionality while preserving most of the data's variance.

## Author
[Rezaul Islam](https://www.linkedin.com/in/md-rezaul-islam-cse/)

## License
This project is open source and available under the [MIT License](License.txt).