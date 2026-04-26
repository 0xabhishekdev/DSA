# Jupyter Setup

This project uses a project-level Conda environment stored at:

```text
.conda/
```

The `.conda/` folder is ignored by Git because environments can be large and machine-specific.

## Activate The Environment

From the project root:

```bash
cd /Users/skynet/Documents/DSA
conda activate /Users/skynet/Documents/DSA/.conda
```

## Start Jupyter Notebook

After activation:

```bash
jupyter notebook
```

Or without activating:

```bash
/Users/skynet/Documents/DSA/.conda/bin/jupyter notebook
```

## Open The First DSA Notebook

Open:

```text
02-dsa/arrays/exercises/01_array_basics.ipynb
```

Use this kernel:

```text
Python (DSA Learning)
```

## Recreate The Environment Later

If the environment is missing:

```bash
conda env create -p ./.conda -f environment.yml
```
