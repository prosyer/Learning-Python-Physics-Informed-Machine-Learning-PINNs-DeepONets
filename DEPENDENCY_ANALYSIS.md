# Dependency Analysis Report

**Date:** 2026-01-21
**Repository:** Learning-Python-Physics-Informed-Machine-Learning-PINNs-DeepONets

## Executive Summary

✅ **Security Status:** No known vulnerabilities detected
⚠️ **Outdated Dependencies:** 1 package (pyDOE)
💡 **Optimization Opportunities:** Multiple improvements identified

---

## Current Dependencies

Based on analysis of all Jupyter notebooks in the repository, the following dependencies are used:

### Core ML/Deep Learning Frameworks
- **PyTorch** (`torch`) - Used in PINNs notebooks
- **JAX** (`jax`, `jaxlib`) - Used in DeepONets notebooks

### Scientific Computing
- **NumPy** - Array operations and numerical computing
- **SciPy** - Scientific computing utilities (used for `scipy.io` and `scipy.interpolate`)

### Machine Learning Utilities
- **scikit-learn** - Used only for `train_test_split` function

### Sampling & Design of Experiments
- **pyDOE** - Latin Hypercube Sampling (LHS)

### Visualization
- **Matplotlib** - Plotting and visualization

### Progress Bars
- **tqdm** - Progress bar for training loops

### Environment-Specific (Not needed for local setup)
- **google.colab** - Only used in Colab notebooks (line 1 in some notebooks)

---

## Security Vulnerabilities

✅ **No known security vulnerabilities detected** in any of the dependencies using `pip-audit`.

---

## Outdated Packages

### 1. pyDOE (⚠️ Critical - Unmaintained)

**Current:** `pyDOE 0.3.8` (last updated ~2018)
**Issue:** This package is no longer maintained
**Recommendation:** Replace with `pyDOE3 1.6.2` (actively maintained fork)

**Migration Notes:**
- `pyDOE3` is a drop-in replacement with the same API
- Simply change `import pyDOE` to remain compatible, or
- Install `pyDOE3` and use `from pyDOE import lhs` (works identically)

---

## Unnecessary Bloat

### 1. Full scikit-learn Installation (⚠️ Moderate)

**Issue:** The repository only uses `sklearn.model_selection.train_test_split`
**Impact:** scikit-learn is a large package (~50MB) with many unused dependencies
**Recommendation:**
- **Option A (Recommended):** Keep scikit-learn for convenience and potential future use
- **Option B (Minimal):** Replace with a simple train-test split implementation (saves ~50MB)

**Simple Alternative Implementation:**
```python
def train_test_split(X, y, test_size=0.2, random_state=None):
    if random_state:
        np.random.seed(random_state)
    indices = np.arange(len(X))
    np.random.shuffle(indices)
    split_idx = int(len(X) * (1 - test_size))
    train_idx = indices[:split_idx]
    test_idx = indices[split_idx:]
    return X[train_idx], X[test_idx], y[train_idx], y[test_idx]
```

**Verdict:** Keep scikit-learn (it's useful and the overhead is acceptable for this type of project)

### 2. Colab Dependencies

**Issue:** `from google.colab import drive` appears in one notebook
**Impact:** Not applicable for local installations
**Recommendation:** This is only needed in Google Colab and doesn't need to be in requirements.txt

---

## Version Recommendations

### Latest Stable Versions (as of January 2026)

| Package | Latest Version | Recommended Version | Notes |
|---------|---------------|---------------------|-------|
| torch | 2.9.1 | 2.9.1 | Latest stable, excellent CUDA support |
| jax | 0.9.0 | 0.9.0 | Latest stable |
| jaxlib | 0.9.0 | 0.9.0 | Must match JAX version |
| numpy | 2.4.1 | 2.3.x or 1.26.x | See compatibility notes below |
| scipy | 1.17.0 | 1.17.0 | Latest stable |
| scikit-learn | 1.8.0 | 1.8.0 | Latest stable |
| matplotlib | 3.10.8 | 3.10.8 | Latest stable |
| pyDOE | 0.3.8 | ❌ Replace | Use pyDOE3 instead |
| pyDOE3 | 1.6.2 | 1.6.2 ✅ | Drop-in replacement |
| tqdm | 4.67.1 | 4.67.1 | Latest stable |

### ⚠️ Important Compatibility Notes

**NumPy 2.x Compatibility:**
- NumPy 2.0+ introduced breaking changes
- JAX 0.9.0 supports NumPy 2.x
- PyTorch 2.9.1 supports NumPy 2.x
- **Recommendation:** Use NumPy 2.3.x for best compatibility, or pin to 1.26.x if issues arise

**JAX/JAXlib Version Matching:**
- JAX and JAXlib versions must match exactly (e.g., both 0.9.0)
- Installation: `pip install jax==0.9.0 jaxlib==0.9.0`

---

## Dependency Optimization Recommendations

### 1. Use pyDOE3 Instead of pyDOE ✅ **High Priority**

**Reason:** pyDOE is unmaintained; pyDOE3 is actively maintained with bug fixes and Python 3.12+ support

**Migration Steps:**
1. Replace `pyDOE>=0.3.8` with `pyDOE3>=1.6.2` in requirements.txt
2. No code changes needed (API is identical)

### 2. Pin NumPy to Avoid Breaking Changes ✅ **High Priority**

**Reason:** NumPy 2.x introduced breaking changes that may affect older code

**Recommendation:** Use `numpy>=2.3.0,<2.5.0` or `numpy>=1.26.0,<2.0.0` for stability

### 3. Specify Minimum Versions ✅ **Medium Priority**

**Reason:** Ensures compatibility and access to required features

**Recommendation:** Use minimum version specifiers (e.g., `torch>=2.0.0`)

### 4. Consider Using pyproject.toml ✅ **Low Priority**

**Reason:** Modern Python packaging standard, better dependency management

**Benefits:**
- More structured metadata
- Better integration with modern tools
- Support for optional dependencies (e.g., `[torch]`, `[jax]`)

---

## Platform-Specific Considerations

### CUDA Support (PyTorch)

**For GPU users:**
```bash
# Check CUDA version
nvidia-smi

# Install PyTorch with appropriate CUDA version
pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cu121  # CUDA 12.1
pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cu118  # CUDA 11.8
```

### JAX Acceleration

**For GPU users (NVIDIA):**
```bash
pip install jax[cuda12_pip]==0.9.0 -f https://storage.googleapis.com/jax-releases/jax_cuda_releases.html
```

**For TPU users:**
```bash
pip install jax[tpu]==0.9.0 -f https://storage.googleapis.com/jax-releases/libtpu_releases.html
```

---

## Installation Size Analysis

Approximate installation sizes (with dependencies):

| Package | Size | Required | Notes |
|---------|------|----------|-------|
| torch | ~800MB | Yes (PINNs) | Includes CUDA binaries |
| jax + jaxlib | ~200MB | Yes (DeepONets) | CPU version |
| numpy | ~30MB | Yes | Core dependency |
| scipy | ~50MB | Yes | Used for I/O and interpolation |
| matplotlib | ~60MB | Yes | Visualization |
| scikit-learn | ~50MB | Mostly | Only uses train_test_split |
| pyDOE3 | ~100KB | Yes | Lightweight |
| tqdm | ~200KB | Yes | Lightweight |

**Total:** ~1.2GB (primarily due to PyTorch)

**Optional Optimization:** Users who only need PINNs or DeepONets could create separate requirement files to avoid installing both PyTorch and JAX.

---

## Recommendations Summary

### Must Do ✅

1. **Replace pyDOE with pyDOE3** - Unmaintained package security risk
2. **Pin NumPy version** - Avoid breaking changes from NumPy 2.x
3. **Match JAX and JAXlib versions** - Required for compatibility

### Should Do 💡

4. **Specify minimum versions** - Ensure feature availability
5. **Add Jupyter as dependency** - Missing from analysis (needed to run notebooks)
6. **Document platform-specific installation** - CUDA/GPU setup instructions

### Could Do 🔧

7. **Create separate requirements files** - `requirements-torch.txt`, `requirements-jax.txt`, `requirements-minimal.txt`
8. **Add development dependencies** - Linters, formatters, testing tools
9. **Migrate to pyproject.toml** - Modern Python packaging

---

## Testing Recommendations

After updating dependencies:

```bash
# Test PyTorch notebooks
python -c "import torch; print(f'PyTorch: {torch.__version__}, CUDA: {torch.cuda.is_available()}')"

# Test JAX notebooks
python -c "import jax; print(f'JAX: {jax.__version__}, Devices: {jax.devices()}')"

# Test all core imports
python -c "import numpy, scipy, matplotlib, sklearn, pyDOE3, tqdm; print('All imports successful')"
```

---

## Migration Checklist

- [ ] Create requirements.txt with updated dependencies
- [ ] Replace pyDOE with pyDOE3 in requirements
- [ ] Pin NumPy to compatible version range
- [ ] Match JAX and JAXlib versions
- [ ] Add jupyter and ipykernel to requirements
- [ ] Document CUDA installation for PyTorch users
- [ ] Document JAX GPU installation for GPU users
- [ ] Test notebooks with new dependencies
- [ ] Update README with installation instructions
- [ ] Consider creating environment.yml for conda users

---

## Conclusion

The repository dependencies are generally well-chosen and secure. The main issue is the use of the unmaintained `pyDOE` package, which should be replaced with `pyDOE3`. All other dependencies are up-to-date and actively maintained.

**Security:** ✅ Excellent (no vulnerabilities)
**Maintenance:** ⚠️ One outdated package (pyDOE)
**Bloat:** ✅ Minimal (all dependencies are used)
**Performance:** ✅ Good (using modern ML frameworks)

**Overall Grade: A-** (would be A+ after replacing pyDOE with pyDOE3)
