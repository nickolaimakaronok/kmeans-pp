# K-Means++ Clustering

An implementation of the **K-Means++** algorithm combining a Python driver with a high-performance **C extension** (via Python/C API). Includes the Elbow Method visualization and a comprehensive test suite.

## Overview

K-Means++ improves on standard K-Means by using a smarter centroid initialization strategy, significantly reducing the chance of poor convergence. The heavy computation (assignment + update loop) runs in C for performance, while the Python layer handles argument parsing, data loading, and K-Means++ initialization.

---

## Project Structure

```
kmeans-pp/
├── kmeans_pp.py          # Main driver: argument parsing, data loading, K-Means++ init
├── kmeansmodule.c        # C extension: core K-Means loop (fit function)
├── setup.py              # Build script for the C extension
├── bonus.py              # Elbow Method visualization using scikit-learn (Iris dataset)
├── elbow.png             # Output graph from bonus.py
├── tests/                # Test input/output files
│   ├── input_1_db_1.txt
│   ├── input_1_db_2.txt
│   ├── output_1.txt
│   └── ...
├── tester.py             # Correctness tester (compares output to expected files)
└── stress_tester.py      # Stress tester for the C extension directly
```

---

## How to Build & Run

### 1. Compile the C extension

```bash
python3 setup.py build_ext --inplace
```

### 2. Run K-Means++

```bash
python3 kmeans_pp.py <K> [max_iter] <eps> <file1.txt> <file2.txt>
```

### Arguments

| Argument    | Required | Description                                  | Valid range     |
|-------------|----------|----------------------------------------------|-----------------|
| `K`         | Yes      | Number of clusters                           | 1 < K < N       |
| `max_iter`  | No       | Maximum iterations (default: 300)            | 0 < iter < 800  |
| `eps`       | Yes      | Convergence threshold (epsilon)              | ≥ 0             |
| `file1`     | Yes      | First input CSV (key + coordinates)          |                 |
| `file2`     | Yes      | Second input CSV (key + coordinates)         |                 |

Input files are merged on the first column (key) via an inner join, then sorted by key.

---

## Example

```bash
python3 kmeans_pp.py 3 100 0.01 tests/input_1_db_1.txt tests/input_1_db_2.txt
```

**Output:**
```
0,5,12
1.4521,2.3310
4.8823,6.1204
...
```

The first line contains the indices of the initial centroids chosen by K-Means++.

---

## Error Handling

| Error message                    | Cause                                  |
|----------------------------------|----------------------------------------|
| `Incorrect number of clusters!`  | K ≤ 1, K ≥ N, or non-integer K        |
| `Incorrect maximum iteration!`   | iter ≤ 0 or iter ≥ 800                |
| `Incorrect epsilon!`             | Negative epsilon or non-numeric value  |
| `An Error Has Occurred`          | Wrong number of arguments or I/O error |

---

## Bonus — Elbow Method

`bonus.py` applies K-Means++ to the **Iris dataset** and plots the Elbow Method graph to find the optimal number of clusters.

```bash
pip install matplotlib scikit-learn
python3 bonus.py
```

Output: `elbow.png`

---

## Testing

> **Before running any tests**, the C extension must be compiled first:
> ```bash
> python3 setup.py build_ext --inplace
> ```
> This generates `mykmeanssp.cpython-*.so` in the current directory.
> Without this step both testers will fail with `ModuleNotFoundError: No module named 'mykmeanssp'`.

### Correctness tester
```bash
python3 tester.py
```

### Stress tester (C extension directly)
```bash
python3 stress_tester.py
```

---

## Implementation Details

**Python layer** (`kmeans_pp.py`):
- Parses and validates all CLI arguments
- Loads two CSV files with Pandas and performs an inner join on the key column
- Runs K-Means++ initialization (NumPy, O(K × N) complexity)
- Prints chosen centroid indices, then delegates to the C module

**C extension** (`kmeansmodule.c`):
- Implements the core assignment + update loop
- Accepts Python lists, allocates memory internally, frees on exit
- Verified with Valgrind — no memory leaks

**Convergence** — stops when all centroid movements are below ε, or `max_iter` is reached.

---

## Tech Stack

- **Python 3** with NumPy and Pandas
- **C** (Python/C API) — compiled via `setuptools`
- **Matplotlib + scikit-learn** — for the bonus visualization
- **Valgrind** — memory leak verification
