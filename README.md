# Mathematics of Machine Learning — Read-along

This repository is a structured reading companion to *Mathematics for Machine Learning* by Marc Peter Deisenroth (with co-authors), built to capture durable notes, proofs, and solved exercises. The layout is optimized for note-taking + Git-based progress logging so your learning compounds over time.

---

## Repo Map

- **Chapters:** `chapters/chXX-*/notes/*.ipynb`, `chapters/chXX-*/exercises/*.ipynb` , and `chapters/chXX-*/example_codes/*.ipynb`
- **Assets:** `assets/` for setup docs, diagrams and exported figures

---

## Master Progress Tracker (Proposed, aligned to common MML structure)

> Check items as you complete reading + notes + exercises. Add sub-items for sections as needed.

- [x] **ch01 — introduction**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [x] **ch02 — linear algebra**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch03 — analytic geometry**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch04 — matrix decompositions**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch05 — vector calculus**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch06 — probability and distributions**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch07 — continuous optimization**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch08 — when models meet data**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch09 — linear regression**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch10 — dimensionality reduction with principal coomponent analysis**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch11 — density estimation with gaussian mixture models**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes
- [ ] **ch12 — classification with support vector machines**
  - [ ] notes
  - [ ] exercises
  - [ ] example codes

---

## How to Use This Repo (daily workflow)

- Read a section → capture **definitions/theorems/proofs/intuition** in `chapters/chXX-*/notes/*.ipynb`.
- Work problems in `chapters/chXX-*/exercises/*.ipynb`.
- Put computational checks or example codes in `chapters/chXX-*/example_codes/*.ipynb` (e.g., verify gradients, visualize geometry).
- Track progress via Git commits (small, frequent, chapter-scoped).

---

## How to Setup This Repo

- Create the repo locally, initialize Git, add `.gitignore`, and push to GitHub.
- Create a Python venv, install Jupyter + scientific stack, and register an IPython kernel.
- Use VS Code (or Jupyter) to run notebooks.
- Install extensions: Markdown All in One, Foam, Paste Image

---

### Python 3.12 + Jupyter setup (macOS only)

> **Note (other OS):** follow the official Python + venv docs for your platform.

#### 1) Verify you’re using Python 3.12

```bash
python3.12 --version
```

#### 2) Create a virtual environment in `.venv`

From the repo root:

```bash
python3.12 -m venv .venv
```

#### 3) Activate the venv

```bash
source .venv/bin/activate
```

#### 4) Upgrade `pip`

```bash
python -m pip install --upgrade pip
```

---

## Install dependencies + create `requirements.txt`

### 5) Install the packages you need

```bash
pip install jupyter ipykernel numpy matplotlib scipy pandas sympy
```

### 6) Create `requirements.txt`

```bash
pip freeze > requirements.txt
```

---

## Recreate the venv from `requirements.txt` (clean install)

If you want to rebuild the environment from scratch:

### 7) Remove the old venv

```bash
deactivate
rm -rf .venv
```

### 8) Create + activate a fresh venv

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### 9) Install from `requirements.txt`

```bash
pip install -r requirements.txt
```

### 10) Register an IPython kernel (recommended for VS Code)

```bash
python -m ipykernel install --user --name mml-py312 --display-name "Python (mml-py312)"
```

---

## Run Jupyter

### Run classic Notebook

```bash
jupyter notebook
```

### Run JupyterLab

```bash
jupyter lab
```

(Stop the server with `Ctrl+C` in the terminal.)

