# numpy-readme
# NumPy Notes & Starter

A clean reference repository for working with **NumPy** (`ndarray`), vectorized math, broadcasting, linear algebra, and array manipulation in Python.

## Overview

NumPy (Numerical Python) provides a high-performance multidimensional array object and tools for working with arrays. Most of the scientific Python stack—including pandas, SciPy, scikit-learn, and PyTorch—builds on or interoperates with NumPy conventions.

## Installation

```bash
pip install numpy
```

Verify the installation:

```bash
python -c "import numpy as np; print(np.__version__)"
```

## Quick Start

```python
import numpy as np

# Create arrays
a = np.array([10, 20, 30, 40])
grid = np.arange(1, 7).reshape(2, 3)

# Vectorized operations
scaled = a * 2
mean_val = grid.mean()

# Broadcasting
centered = grid - grid.mean(axis=0, keepdims=True)

print("Scaled:", scaled)
print("Mean:", mean_val)
print("Centered:\n", centered)
```

## Core Concepts

| Concept | Typical API | Why It Matters |
| --- | --- | --- |
| Array creation | `np.array`, `np.zeros`, `np.arange`, `np.linspace` | Contiguous memory layout with explicit `dtype` |
| Shape & views | `.shape`, `.reshape()`, slicing | Zero-copy views avoid unnecessary allocations |
| Vectorization | `+`, `*`, `np.exp`, `np.where` | Delegates loops to compiled C/SIMD routines |
| Broadcasting | `axis`, `keepdims`, `np.newaxis` | Aligns mismatched shapes without duplicating data |
| Linear algebra | `@`, `np.linalg.solve`, `np.linalg.svd` | Matrix multiplication, decompositions, and systems |

## Repository Structure

```text
.
├── README.md
├── notebooks/
└── scripts/
```

## Resources

- [NumPy Documentation](https://numpy.org/doc/)
- [NumPy User Guide](https://numpy.org/doc/stable/user/index.html)
- [NumPy API Reference](https://numpy.org/doc/stable/reference/index.html)

## License

Add your preferred license (for example, MIT) before publishing.
