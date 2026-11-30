# Leakage-Controlled Explainable Machine Learning for Freshwater WQI Prediction

Research code for the manuscript **“Leakage-controlled explainable machine learning for freshwater WQI prediction and candidate monitoring reduction.”**

This repository contains Python validation workflows and an R analysis script. The repository does **not** currently include the original water-quality dataset or the manuscript files. Add only data that you have permission to share, and remove personal or confidential information before publishing.

## Repository contents

- `src/python/repeated_wqi_validation.py` — repeated cross-validation workflow for WQI regression and classification.
- `src/python/external_validation_analysis.py` — external-data audit and validation analysis script.
- `src/r/wqi_analysis.R` — R-based exploratory and statistical analysis workflow.
- `requirements.txt` — Python dependencies.
- `CITATION.cff` — software citation metadata.

## Main Python workflow

The repeated-validation script documents the following design:

- Five-fold cross-validation repeated ten times.
- Training-fold median imputation.
- Training-fold scaling for scale-sensitive models.
- Fold-specific Random Forest predictor ranking.
- Paired full-versus-reduced Random Forest comparison.
- Predictor-ranking stability across validation folds.
- Repeated three-class classification.
- Summary metrics and publication-oriented outputs.

The script describes this as repeated cross-validation with prespecified model settings, **not nested cross-validation**. Feature importance and perturbation outputs should be interpreted as predictive associations, not causal effects.

## Installation

Use Python 3.10 or later, create a virtual environment, and install dependencies:

```bash
python -m venv .venv
```

Activate it:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install packages:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the repeated WQI validation

Place your authorized dataset in the project (for example, `data/raw/water_quality.xlsx`) and run:

```bash
python src/python/repeated_wqi_validation.py \
  --data data/raw/water_quality.xlsx \
  --sheet 0 \
  --target WQI \
  --output results
```

For a CSV dataset:

```bash
python src/python/repeated_wqi_validation.py \
  --data data/raw/water_quality.csv \
  --target WQI \
  --output results
```

Check the dataset's actual column names before running. Specify an ID column and any additional excluded variables when appropriate. Do not include WQI-derived variables as predictors if doing so would cause target leakage.

## External validation script: important setup note

`src/python/external_validation_analysis.py` currently refers to input files using fixed `/mnt/data` paths and expects external CSV and manuscript DOCX files that are not included in this ZIP. It is **not yet a portable, end-to-end external validation workflow**. Before relying on it, replace those fixed paths with command-line arguments or project-relative paths, document the required input columns, and verify the analysis using the actual authorized source files.

## Data and reproducibility

- Keep private, restricted, or participant-identifiable data out of a public repository.
- Document dataset provenance, permissions, units, column definitions, and preprocessing.
- Record software versions, random seeds, and analysis settings.
- Do not upload generated results unless they have been checked and are appropriate to share.
- Add figures and result tables only after reproducing them from the documented workflow.

See `docs/methodology.md` and `docs/reproducibility.md` for project documentation.

## Citation

Please cite the associated manuscript and the archived software release when using this workflow. See `CITATION.cff`.

## License

See `LICENSE`.
