# Project Setup Guide

This project requires the following Python libraries:

- pandas
- matplotlib
- seaborn
- scikit-learn

## 📦 Installation

You can install the dependencies using **uv**, **pip**, or **conda**.

---

### Using uv

```bash
uv add pandas matplotlib seaborn scikit-learn
```
If you’re using a `project.toml` file:
```bash
uv sync
```
---

### Using pip

```bash
pip install pandas matplotlib seaborn scikit-learn
```

If you’re using a `project.toml` file:

```bash
pip install .
```

---

### Using conda

```bash
conda install pandas matplotlib seaborn scikit-learn -c conda-forge
```

---

