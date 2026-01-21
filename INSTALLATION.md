# Installation Guide

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/jdtoscano94/Learning-Python-Physics-Informed-Machine-Learning-PINNs-DeepONets.git
cd Learning-Python-Physics-Informed-Machine-Learning-PINNs-DeepONets
```

### 2. Create Virtual Environment (Recommended)
```bash
# Using venv
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Or using conda
conda create -n piml python=3.11
conda activate piml
```

### 3. Install Dependencies

#### Option A: Full Installation (Both PINNs and DeepONets)
```bash
pip install -r requirements.txt
```

#### Option B: PINNs Only (PyTorch)
```bash
pip install -r requirements-torch.txt
```

#### Option C: DeepONets Only (JAX)
```bash
pip install -r requirements-jax.txt
```

## Platform-Specific Installation

### GPU Support (NVIDIA CUDA)

#### PyTorch with CUDA
```bash
# Check your CUDA version
nvidia-smi

# For CUDA 12.1
pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cu121

# For CUDA 11.8
pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cu118

# Then install remaining dependencies
pip install -r requirements.txt
```

#### JAX with CUDA
```bash
# For CUDA 12
pip install jax[cuda12_pip]==0.9.0 -f https://storage.googleapis.com/jax-releases/jax_cuda_releases.html

# Then install remaining dependencies
pip install -r requirements-jax.txt
```

### Apple Silicon (M1/M2/M3)

```bash
# PyTorch has native Apple Silicon support
pip install -r requirements.txt

# JAX on Apple Silicon (uses CPU)
pip install -r requirements.txt
```

### CPU Only

The default `requirements.txt` installs CPU-only versions of PyTorch and JAX.

```bash
pip install -r requirements.txt
```

## Verify Installation

### Test PyTorch Installation
```python
import torch
print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"CUDA version: {torch.version.cuda if torch.cuda.is_available() else 'N/A'}")
```

### Test JAX Installation
```python
import jax
print(f"JAX version: {jax.__version__}")
print(f"Available devices: {jax.devices()}")
```

### Test All Dependencies
```python
import torch
import jax
import numpy as np
import scipy
import matplotlib.pyplot as plt
import sklearn
from pyDOE import lhs
import tqdm

print("✅ All dependencies successfully imported!")
```

## Running Notebooks

### Jupyter Notebook
```bash
jupyter notebook
```

### Jupyter Lab
```bash
pip install jupyterlab
jupyter lab
```

### VS Code
1. Install the Jupyter extension
2. Open any `.ipynb` file
3. Select your Python environment

## Common Issues

### Issue: `ModuleNotFoundError: No module named 'pyDOE'`

**Solution:**
```bash
pip install pyDOE3
```

See [MIGRATION_GUIDE.md](MIGRATION_GUIDE.md) for details.

### Issue: PyTorch not using GPU

**Check:**
```python
import torch
print(torch.cuda.is_available())
```

**Solutions:**
1. Verify NVIDIA drivers: `nvidia-smi`
2. Reinstall PyTorch with CUDA support (see above)
3. Check CUDA compatibility: [PyTorch Get Started](https://pytorch.org/get-started/locally/)

### Issue: JAX not using GPU

**Check:**
```python
import jax
print(jax.devices())
```

**Solution:**
Install JAX with CUDA support (see above)

### Issue: NumPy compatibility warnings

**Solution:**
```bash
pip install "numpy>=2.3.0,<2.5.0"
```

## Requirements Files

| File | Description | Use Case |
|------|-------------|----------|
| `requirements.txt` | All dependencies | Full installation |
| `requirements-torch.txt` | PyTorch + basics | PINNs only |
| `requirements-jax.txt` | JAX + basics | DeepONets only |
| `requirements-dev.txt` | Development tools | Contributors |

## Updating Dependencies

### Update all packages
```bash
pip install --upgrade -r requirements.txt
```

### Update specific package
```bash
pip install --upgrade torch
```

### Check for security issues
```bash
pip install pip-audit
pip-audit
```

## Development Installation

For contributors:

```bash
# Clone and install in editable mode
git clone https://github.com/jdtoscano94/Learning-Python-Physics-Informed-Machine-Learning-PINNs-DeepONets.git
cd Learning-Python-Physics-Informed-Machine-Learning-PINNs-DeepONets

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install development dependencies
pip install -r requirements-dev.txt

# Run tests
pytest

# Run linters
black .
ruff check .
```

## System Requirements

### Minimum Requirements
- Python 3.9+
- 4GB RAM
- 2GB free disk space

### Recommended Requirements
- Python 3.11+
- 16GB RAM
- 10GB free disk space (with CUDA)
- NVIDIA GPU with CUDA 11.8+ (optional, for GPU acceleration)

## Getting Help

1. Check [DEPENDENCY_ANALYSIS.md](DEPENDENCY_ANALYSIS.md) for detailed dependency information
2. See [MIGRATION_GUIDE.md](MIGRATION_GUIDE.md) for pyDOE to pyDOE3 migration
3. Review the [README.md](README.md) for project overview
4. Open an issue on GitHub if problems persist

## Next Steps

After installation:
1. Navigate to the `PINNs/` folder for Physics-Informed Neural Networks examples
2. Navigate to the `DeepONets/` folder for Deep Operator Networks examples
3. Check the [YouTube tutorials](README.md) for video walkthroughs
