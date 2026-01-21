# Migration Guide: pyDOE to pyDOE3

## Why Migrate?

`pyDOE` (Design of Experiments for Python) has not been updated since 2018 and is no longer maintained. `pyDOE3` is an actively maintained fork with:

- ✅ Python 3.9+ support (including 3.12+)
- ✅ Bug fixes and improvements
- ✅ Active maintenance and community support
- ✅ Same API (drop-in replacement)
- ✅ Better documentation

## Migration Steps

### Step 1: Update Requirements

**Old (requirements.txt):**
```
pyDOE>=0.3.8
```

**New (requirements.txt):**
```
pyDOE3>=1.6.2
```

### Step 2: Update Code (Two Options)

#### Option A: No Code Changes (Recommended for this repo)

The import statements in the notebooks already use:
```python
from pyDOE import lhs
```

This will work with `pyDOE3` without any code changes because `pyDOE3` maintains backward compatibility with the `pyDOE` namespace.

**Just install pyDOE3:**
```bash
pip uninstall pyDOE
pip install pyDOE3>=1.6.2
```

#### Option B: Explicit Import (Optional)

If you want to be explicit about using pyDOE3:

**Old:**
```python
from pyDOE import lhs
```

**New:**
```python
from pyDOE3 import lhs
```

Both work identically!

### Step 3: Verify Installation

```bash
# Check installed version
pip show pyDOE3

# Test import
python -c "from pyDOE import lhs; print('Success!')"
```

## No Notebook Changes Required!

Since the notebooks use `from pyDOE import lhs`, and `pyDOE3` provides backward-compatible imports, **no changes to the notebook code are necessary**. Just update your installed packages.

## API Compatibility

All functions used in this repository are 100% compatible:

| Function | pyDOE 0.3.8 | pyDOE3 1.6.2 | Compatible? |
|----------|-------------|--------------|-------------|
| `lhs(n, samples)` | ✅ | ✅ | ✅ Yes |
| `lhs(n, samples, criterion=None)` | ✅ | ✅ | ✅ Yes |

## Installation Commands

### Uninstall old package
```bash
pip uninstall pyDOE -y
```

### Install new package
```bash
pip install pyDOE3>=1.6.2
```

### Or update all requirements
```bash
pip install -r requirements.txt
```

## Troubleshooting

### Issue: Import error after installation

**Symptom:**
```python
ImportError: No module named 'pyDOE'
```

**Solution:**
```bash
pip install pyDOE3
```

### Issue: Both packages installed

**Check:**
```bash
pip list | grep -i pydoe
```

**Solution:**
```bash
pip uninstall pyDOE pyDOE3 -y
pip install pyDOE3>=1.6.2
```

## Testing After Migration

Run this in Python to verify everything works:

```python
import numpy as np
from pyDOE import lhs

# Test Latin Hypercube Sampling
n = 2  # number of variables
samples = 100  # number of samples
lhs_samples = lhs(n, samples)

print(f"Generated {samples} samples for {n} variables")
print(f"Shape: {lhs_samples.shape}")
print(f"Min: {lhs_samples.min()}, Max: {lhs_samples.max()}")
print("✅ Migration successful!")
```

Expected output:
```
Generated 100 samples for 2 variables
Shape: (100, 2)
Min: 0.0..., Max: 0.9...
✅ Migration successful!
```

## Additional pyDOE3 Features

While not used in this repository, `pyDOE3` includes additional improvements:

- Better random state control
- Improved documentation
- Additional sampling methods
- Better error messages
- Modern Python packaging

## Summary

✅ **Migration Difficulty:** Easy (drop-in replacement)
✅ **Code Changes Required:** None
✅ **Testing Required:** Minimal (verify imports work)
✅ **Risk Level:** Very Low
✅ **Recommended:** Yes (High Priority)

## Questions?

If you encounter any issues during migration, please:
1. Check the [pyDOE3 documentation](https://github.com/relf/pyDOE3)
2. Verify you've uninstalled the old `pyDOE` package
3. Ensure you're using Python 3.9+
