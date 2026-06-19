# NovaBank - Churn / Term-Deposit Prediction

Analytics Methods and Frameworks project. The notebook builds a customer-prioritisation
framework for NovaBank: it frames the business problem, prepares the Portuguese bank
direct-marketing data, trains a Logistic Regression baseline and an XGBoost model,
evaluates them with imbalance-aware metrics (PR-AUC, Precision@Top-K), and turns the
scores into an operational retention policy.

## Contents

| File | Description |
|------|-------------|
| `Analytics_Methods_Project_NovaBank.ipynb` | Main analysis notebook (run this) |
| `requirements.txt` | Python dependencies |
| `bank-additional-full.csv` | Working dataset used by the notebook (41,188 rows) |
| `bank-additional.csv` | 10% random subsample of the above |
| `bank-full.csv`, `bank.csv` | Older dataset family (loaded for comparison only) |
| `*-names.txt` | Original dataset documentation |
| `feature_importance.png`, `model_comparison_curves.png` | Figures produced by the notebook |
| `Executive Memo - NovaBank.pdf`, `Analytics Method and Framework Slides.pdf` | Supporting deliverables |

## Requirements

- **Python 3.9 or newer**
- The packages listed in `requirements.txt`: `pandas`, `numpy`, `scikit-learn`,
  `xgboost`, `matplotlib`, `ipykernel`

## Setup

The steps below create an isolated virtual environment, install the dependencies, and
register a Jupyter kernel. Run them from the project root.

### Windows (PowerShell)

```powershell
# 1. Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2. Install the dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

# 3. (optional) register the environment as a Jupyter kernel
python -m ipykernel install --user --name novabank --display-name "Python (NovaBank)"
```

> If activation is blocked by the execution policy, run
> `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in the same window and
> activate again.

### macOS / Linux (bash)

```bash
# 1. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 2. Install the dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

# 3. (optional) register the environment as a Jupyter kernel
python -m ipykernel install --user --name novabank --display-name "Python (NovaBank)"
```

## Running the notebook

You can use whichever interface you prefer.

**Jupyter (browser):**

```bash
pip install jupyter           # if not already installed
jupyter lab                   # or: jupyter notebook
```

Then open `Analytics_Methods_Project_NovaBank.ipynb` and, from the kernel menu, select
**Python (NovaBank)** (or your active virtual environment).

**VS Code:** open the folder, open the `.ipynb`, and pick the `.venv` interpreter /
the **Python (NovaBank)** kernel in the top-right kernel selector.

**Command line (run end to end, no UI):**

```bash
jupyter nbconvert --to notebook --execute --inplace Analytics_Methods_Project_NovaBank.ipynb
```

Run the cells top to bottom. The notebook reads the CSV files from the project root, so
keep them alongside the notebook. Executing it regenerates `feature_importance.png` and
`model_comparison_curves.png`.

## Reproducibility

The analysis is deterministic: the train/test split and both models use
`random_state=42`, so re-running the notebook from top to bottom reproduces the same
data partition, metrics, and figures.

## Troubleshooting

- **`ModuleNotFoundError`** - the virtual environment isn't active or the notebook is
  using a different kernel. Re-activate the environment and select the
  **Python (NovaBank)** kernel.
- **`FileNotFoundError` on a `.csv`** - run the notebook from the project root so the
  CSV files sit next to it.
- **`xgboost` fails to import on macOS** - install the OpenMP runtime with
  `brew install libomp`.
