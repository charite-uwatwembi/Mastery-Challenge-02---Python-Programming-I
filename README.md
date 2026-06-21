# Mastery Challenge 02: Python Programming I

A comprehensive Python mastery challenge implementing linear algebra operations from scratch and building a nearest-centroid classifier as a CSV-driven data pipeline.

## Overview

This project demonstrates core Python programming concepts through two main components:

### Part 1: Linear Algebra Foundations
Implements fundamental linear algebra operations **without external libraries** (no NumPy):
- **Vector operations**: addition, scaling, dot product, magnitude
- **Matrix operations**: matrix-vector multiplication, matrix-matrix multiplication, determinant
- Geometric transformations and their relationship to determinants

### Part 2: Machine Learning Pipeline
A modular nearest-centroid classifier that processes CSV data:
- **Data loading** via Python's `csv` module
- **Data cleaning** with duplicate detection
- **Centroid computation** (feature averaging per class)
- **Classification & accuracy evaluation** using squared Euclidean distance

## Files

- **`Mastery_Challenge_02.ipynb`** — Main notebook with all code, documentation, and execution
- **`eai_records.csv`** — Training data with animal records (cat, dog, fish) and features
- **`LICENSE`** — Project license

## Project Structure

### Part A: Vectors
```python
add_vectors(v1, v2)        # Element-wise addition
scale_vector(scalar, v)    # Scalar multiplication
dot_product(v1, v2)        # Inner product (loop-based)
vector_length(v)           # Euclidean magnitude
```

### Part B: Matrices
```python
mat_vec_multiply(M, v)     # Matrix-vector product
mat_mat_multiply(A, B)     # Matrix-matrix product
determinant(M)             # Determinant for 2×2 matrices
```

### Part C: ML Pipeline
```python
load_records(path)         # Load CSV data
clean_records(records)     # Remove invalid/duplicate entries
compute_centroids(records) # Calculate mean feature vectors per class
classify(features, centroids)      # Nearest-centroid prediction
accuracy(records, centroids)       # Evaluate classifier performance
main(path)                 # Execute full pipeline
```

## Running the Notebook

1. Ensure `eai_records.csv` is in the same directory as the notebook
2. Open `Mastery_Challenge_02.ipynb` in Jupyter/JupyterLab/VS Code
3. Run all cells sequentially to execute the complete pipeline

## Sample Output

### Part A: Vector Operations
```
add_vectors([1, 2], [3, 4]) -> [4, 6]
scale_vector(3, [2, 1]) -> [6, 3]
dot_product([1, 2], [3, 4]) -> 11
vector_length([3, 4]) -> 5.0
```

### Part B: Matrix Operations
```
mat_vec_multiply([[2,1],[0,3]], [1,1]) -> [3, 3]
determinant([[2,1],[0,3]]) -> 6

T applied to e1 = [1,0]  -> [2, 1]
T applied to e2 = [0,1]  -> [0, 1]
det(T) -> 2
```

### Part C: ML Pipeline (eai_records.csv)
```
Number of records loaded:     325
Number of records after cleaning: 301
Centroids:  {'dog': [0.909, 0.295], 'cat': [0.199, 1.09], 'fish': [0.705, 0.097]}
Accuracy:   1.0
```

## Key Concepts

- **Pure Python implementation** — no external libraries, emphasizing core algorithms
- **Modular design** — each function has a single, testable responsibility
- **CSV-driven pipeline** — demonstrates real-world data processing workflow
- **Geometric intuition** — connects linear algebra to machine learning concepts

## Levels of Mastery

- **Level 1**: Basic data loading and record counting
- **Level 2**: Data cleaning and duplicate detection
- **Level 3**: Centroid computation with proper averaging
- **Level 4**: Complete classification pipeline with accuracy metrics

## License

See [LICENSE](LICENSE) file for details.