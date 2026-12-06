# K-means clustering: Python with a C extension

A course project from Software Project at Tel Aviv University, built with Valeria Vaisman. Grade: 100.

## What it does
Groups N data points into K clusters with the k-means algorithm, split across two languages:

- **Python** (NumPy, pandas) reads and joins the input, and picks the starting centroids with **k-means++**: each new centroid is drawn with probability proportional to its squared distance from the nearest centroid already chosen.
- **C** runs the main loop: assign every point to its nearest centroid, recompute the centroids, and repeat until they stop changing or `MAX_ITER` is reached.
- The C code is exposed to Python as a native extension module, `mykmeanssp`, through the **Python C API**. Python calls `mykmeanssp.fit(...)`, which converts Python lists to C arrays and back, and frees all the memory it allocated.

## Files
| File | What's in it |
|---|---|
| `kmeans.pp.py` | Input handling, k-means++ initialization, and the call into C |
| `kmeans.c` | The clustering loop and the C API bindings |
| `setup.py` | Builds the `mykmeanssp` extension |

## Run it
```
python setup.py build_ext --inplace
python kmeans.pp.py K [MAX_ITER] input_1.csv input_2.csv
```
- The two CSV files share an index in their first column and are joined on it.
- `MAX_ITER` defaults to 300.
- The output is the indices of the initial centroids, then the final centroids, rounded to 4 decimal places.
