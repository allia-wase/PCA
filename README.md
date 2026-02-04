# PCA Implementation

Principal Component Analysis (PCA) implemented from scratch using NumPy for dimensionality reduction on African education data.

## Steps Implemented
1. Data standardization: `(X - mean) / std`
2. Covariance matrix calculation
3. Eigendecomposition (sorted by eigenvalues)
4. Projection onto principal components (95% variance retained)

## Requirements
- Python 3.x
- NumPy, pandas, matplotlib
- Dataset: `Upper Secondary.csv`

## Usage
1. Upload dataset
2. Run code cells sequentially (Steps 1-8)
3. View numeric outputs and compact visualizations

## Output
- Clean numeric matrices (no NaN values)
- Reduced dataset shape: `(n_samples, k_components)`
- Two compact plots:
  • Original vs. PCA-transformed data
  • Cumulative explained variance