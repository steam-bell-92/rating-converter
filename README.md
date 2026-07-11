# Rating Converter

## Overview

This project analyzes the relationship between CodeChef and Codeforces ratings and trains a univariate linear regression model to estimate an equivalent rating on the other platform. The analysis, plots, and training logic are kept intact, while the repository is organized into a reproducible project structure.

## Problem Statement

Competitive programming profiles often show ratings on different platforms. This project studies the relationship between those ratings and builds a simple conversion model that can estimate a comparable rating between CodeChef and Codeforces.

## Dataset

Dataset source: placeholder / not documented in the repository.

The working dataset is stored locally at `data/raw/final_cccf.csv`.

## Technologies Used

- Python
- NumPy
- pandas
- matplotlib
- seaborn
- Plotly

## Project Structure

- `data/raw/` stores the source CSV used for analysis.
- `data/processed/` is reserved for cleaned or derived datasets if needed later.
- `notebooks/` contains the cleaned Jupyter notebook used for EDA and training.
- `src/` contains the script version of the training pipeline.
- `WEBSITE/` contains the existing frontend demo.
- `images/` is reserved for future screenshots and visual assets.
- `requirements.txt` lists the Python dependencies used in the project.
- `.gitignore` keeps local build and environment files out of version control.

## Workflow

1. Load the dataset from `data/raw/final_cccf.csv`.
2. Inspect the data and summarize key statistics.
3. Visualize the relationship between CodeChef and Codeforces ratings.
4. Remove outliers using the IQR-based workflow used in the original analysis.
5. Train a univariate linear regression model with gradient descent.
6. Evaluate the fitted line with an R² score and test rating conversions.

## Results

The preserved training workflow produces a fitted model close to `y = 0.9155x - 184.9688` with an R² score of about `0.3923` on the cleaned dataset used in the script.

## Future Improvements

- Add a small reproducible training entry point that saves model parameters.
- Store cleaned outputs in `data/processed/` for downstream reuse.
- Add automated tests for the rating conversion functions and training workflow.
- Keep the notebook and script outputs synchronized as the project evolves.
