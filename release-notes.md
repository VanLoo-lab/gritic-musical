# gritic-musical release notes

## 0.4.12

### Changed

- Synchronized the package version to `0.4.12` with the rest of the GRITIC suite.

## 0.4.10

### Changed

- Synchronized the package version to `0.4.10` with the rest of the GRITIC suite.
- Deferred NumPy/Pandas/Numba imports in `gritic_musical` (`__init__.py` and `catalog.py`) so catalog path and metadata lookups stay lightweight.

### Fixed

- Improved Cornet line-search numerical stability for extreme log-rates.

## 0.4.8

### Changed

- Replaced the per-row SciPy `Newton-CG` Python embedding loops in `gritic_musical.cornet` with a fused Numba Cholesky-Newton solver (`_cornet_step_block` and `_update_embeddings`) using a hybrid BLAS Hessian (`n_other >= 64` and `dim >= 8`), progressive diagonal damping with a safeguarded steepest-ascent fallback, a cancellation-free `expm1`/Taylor Armijo check, cached `gammaln_sum` evaluation in `poisson_llh()` / `elbo_cornet()`, and removal of unused per-iteration Cornet helper kernels.
- Flattened `(n_components, replicate)` dispatch in `DenovoSig._run_jobs()` (largest `n_components` first) and `(grid_point, replicate)` dispatch in `DenovoSig.validate_grid()` with `chunksize=1` on `parallel_map()`, compact `_ReplicateResult` worker payloads omitting input count matrices, and an early skip of `OptimalK` gap-statistic evaluation in `_select_n_components()` when only one component count is tested.

## 0.4.7

### Fixed

- `worker_pool(1)` and parent-side `warm_jit()` now limit active Numba threads via `numba.set_num_threads(1)` without modifying `NUMBA_NUM_THREADS` in the parent environment, preventing `RuntimeError` during cold Numba compilation when `NUMBA_NUM_THREADS` was already initialized to multiple threads.
- Worker pool initialization enforces single-thread BLAS/OpenMP and Numba limits inside `spawn`, `fork`, and `forkserver` worker processes without polluting a shared `forkserver` daemon's environment.
- `cornet.warm_jit()` compiles both rank-1 (`n_components=1`) and rank-2 (`n_components=2`) kernel specializations.
- `DenovoSig.fit()` retains per-rank replicate iteration counts and convergence flags (`n_iter_all`, `converged_all`), and `wrappedMVNMF.fit()` exposes `n_iter` and `converged`.
- `Cornet.__init__()` rejects identically zero matrices, and `Cornet` / `initialize_mat()` raises an explicit `ValueError` when `init='nndsvd'` produces a zero signature component instead of propagating `NaN`s.
- Documented `worker_pool(1)`'s single-thread-caller assumption with respect to process-wide thread limits and NumPy's legacy global RNG.

## 0.4.6

### Changed

- `worker_pool(..., warm_cornet=True)` warms Cornet's Numba JIT kernels under a single-thread limit before spawning fresh worker processes, and `worker_pool(1)` and worker initializers consistently enforce `NUMBA_NUM_THREADS=1` / `numba.set_num_threads(1)`.
- `Cornet.fit()` materializes contiguous `aux_by_sample` slices before updating sample embeddings.

## 0.4.5

First release of the GRITIC fork, based on Park Lab MuSiCal `2b0c246`. It needs Python 3.13 or later, follows [SPEC 0](https://scientific-python.org/specs/spec-0000/) for minimum dependency versions, and installs with pip or uv. Harvard's licence covers the installed application, with Park Lab's MIT notice covering portions of `gritic_musical.cornet` adapted from Sonata v0.1.0. [Installation](README.md#install) · [Licensing](README.md#licence)

### Upgrading from Park Lab MuSiCal

| Park Lab MuSiCal | gritic-musical |
| --- | --- |
| `import musical` | `import gritic_musical` |
| `pip install sonata-tools` (`sonata` and `anndata`) for `method="cornet"` | Built in natively via NumPy and Numba (`gritic_musical.Cornet`) |
| `musical.preprocessing.remove_samples_based_on_gini(H, X)` | `gritic_musical.remove_gini_outliers(H, X)` (or `gritic_musical.preprocessing.remove_gini_outliers(H, X)`) |
| `setup.py` with undeclared runtime requirements | `pyproject.toml` (`pip` or `uv`) with explicit SPEC 0 floors and uncapped `pandas>=2.3` |

### Added

- `gritic_musical.worker_pool(ncpu, *, warm_cornet=False)` shares a single single-threaded worker pool across nested `DenovoSig.fit()`, `wrappedMVNMF.fit()`, `assign_grid()`, `validate()`, `validate_grid()` and multi-pass cohort discovery calls instead of creating a new `multiprocessing.Pool` for every candidate component count or simulated grid point.
- `gritic_musical.remove_gini_outliers` (also exported from `gritic_musical.preprocessing`) identifies high-Gini outlier samples after zeroing sub-mutation or sub-0.1% active-set NNLS residuals, returning `(samples_to_keep, outlier_signatures_by_sample)` directly without allocating per-signature copies of `X`.
- Hatchling `pyproject.toml` metadata declaring PEP 794 `import-names = ["gritic_musical"]`, `requires-python = ">=3.13"`, and explicit SPEC 0 / suite runtime floors (`matplotlib>=3.11`, `numba>=0.62`, `numpy>=2.3`, `pandas>=2.3`, `scikit-learn>=1.7`, `scipy>=1.15`, `seaborn>=0.13`, `threadpoolctl>=3.5`).

### Changed

- The Python import package is renamed from `musical` to `gritic_musical` so it can be installed alongside upstream `MuSiCal` without namespace collisions.
- `gritic_musical.Cornet` replaces the external `sonata` / `anndata` wrapper with a native NumPy and Numba `float64` implementation adapted from Sonata v0.1.0. It coerces `float32` inputs to `float64`, supports seeded `"flat"` initialization, reports actual `n_iter` and `converged` attributes, and preserves the caller's global NumPy RNG state on seeded direct `Cornet.fit()` calls.
- When `ncpu=1`, parallel stages execute serially in-process without spawning a 1-worker `multiprocessing.Pool`, bound BLAS/OpenMP and Numba to one thread, and isolate worker RNG mutations from the caller.
- When `ncpu>1`, worker processes start with single-thread BLAS/OpenMP/Numba environment and `threadpoolctl` limits, warm Cornet's Numba JIT kernels once per worker, restore parent environment variables immediately after pool creation, and terminate cleanly on exceptions or `SIGINT`/`SIGTERM`.
- The tutorial notebooks in `examples/` use `gritic_musical`, `remove_gini_outliers`, and the standard `python3` Jupyter kernel metadata.
- `examples/data/simulated_example.Skin.Melanoma.model.pkl` is re-serialized as `gritic_musical.denovo.DenovoSig` (with default `seed`, `tmb_factor`, `cluster_metric`, and `cornet_dim_embeddings` attributes) using public `pandas.DataFrame` and `pandas.Index` constructors so plain `pickle.load` does not depend on private pandas 1.x `BlockManager` internals removed in pandas 4.

### Fixed

- `DenovoSig._reinstantiate` instantiates `type(self)` rather than hardcoding `DenovoSig`, forwards `cluster_metric`, and draws distinct deterministic child seeds during `validate()` and `validate_grid()` when `seed` is set.
- Seeded `DenovoSig.fit()`, `validate()`, and `validate_grid()` isolate and restore the caller's global NumPy RNG stream and produce bit-identical results for `ncpu=1` and `ncpu>1`.
- Deterministic `wrappedMVNMF._job` and `SparseNNLSGrid._job` no longer call unseeded `np.random.seed()`.
- `Cornet.fit()` guards zero-ELBO denominators when testing relative convergence and handles rank-deficient count matrices during `separableNMF` initialization.
- `preprocessing.gini` returns `0.0` on empty or all-zero arrays instead of dividing `0 / 0` (`NaN`), and `remove_gini_outliers` safely handles zero-mutation sample columns.
- `preprocessing.n_remove_gini` uses an integer `max_n_remove`, detects pure single-sample outlier components (`[0, ..., 0, c]`), never removes zero-exposure samples, and looks ahead across shared multi-sample outliers when removing the largest outlier alone temporarily increases Gini.
- `catalog.py` closes all `importlib.resources` file handles via context managers (eliminating `ResourceWarning` file-descriptor leaks) and allows `Catalog(W, name=None)`.
- `OptimalK.select` suppresses `log(0)` `RuntimeWarning` when within-cluster dispersion is zero.
- Replaced positional `.sum(1)` calls in `refit.py`, `denovo.py`, and `nnls_sparse.py` with `.sum(axis=1)`, and replaced ragged `pd.DataFrame.from_dict(..., orient="index")` calls in `DenovoSig.plot_selection()` and `plot.plot_silhouettes()` with explicit `np.nan`-padded rectangular arrays, resolving all `Pandas4Warning` deprecations.

### Removed

- `preprocessing.remove_samples_based_on_gini` (replaced by `remove_gini_outliers`), `Cornet`'s `keep_model` parameter, `utils.beta_divergence_deprecated`, `setup.py`, `MANIFEST.in`, and the external `sonata-tools` / `anndata` dependency.
