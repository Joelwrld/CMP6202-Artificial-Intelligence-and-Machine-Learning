# CMP6202-Artificial-Intelligence-and-Machine-Learning
CMP6202 machine learning project comparing logistic regression and a decision tree for predicting office occupancy from CO₂ readings alone.
# Predicting Office Occupancy from CO₂

This CMP6202 project tests how well indoor CO₂ concentration (ppm) predicts whether an office is occupied. It compares logistic regression and a depth-2 decision tree with a majority-class baseline. The target is `Occupancy`, where `0` means unoccupied and `1` means occupied.

## How to run the code

Install Python 3.12. On GitHub, select **Code → Download ZIP**, extract it, and open a terminal in the folder containing `train.py`. Keep the `data` folder next to the script.

### Windows (PowerShell)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe train.py
```

### macOS or Linux

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python train.py
```

## Dataset

The original files are included in `data/`.

| File | Purpose |
| --- | --- |
| `datatraining.txt` | Cross-validation and model fitting |
| `datatest.txt` | First held-out evaluation |
| `datatest2.txt` | Second held-out evaluation |

Source and licence are available at the [UCI Occupancy Detection dataset page](https://doi.org/10.24432/C5X01N). The dataset is credited to Luis Candanedo and distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The script sorts records by timestamp and uses five expanding-window validation folds on the training file. It fits the final models on the full training file and evaluates the two test sets separately. CO₂ concentration is the only model input.

## Outputs

Running `train.py` creates or updates these files in `results/`.

| File | Contents |
| --- | --- |
| `metrics.csv` | Accuracy, precision, recall, F1 and confusion matrix counts by model and split |
| `cross_validation.csv` | F1 scores for each training fold, plus their mean and standard deviation |
| `confusion_matrices.png` | Confusion matrices for logistic regression and the decision tree on both test sets |
| `tree_rules.txt` | Decision tree rules and CO₂ thresholds |
