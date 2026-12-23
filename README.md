# Rating Converter

## Problem Statement

CodeChef and Codeforces use different rating scales, with no direct standard conversion between them.

## Solution

**Problem:** Comparable ratings across the two platforms are difficult to estimate consistently.

**Solution:** The project analyzes the relationship in the included dataset and fits a univariate linear regression model with gradient descent.

## Project Structure

```text
rating-converter/
├── code/
│   ├── model.ipynb
│   └── model.py
├── data/
│   └── final_cccf.csv
├── web/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── .gitignore
├── LICENSE.md
├── README.md
└── requirements.txt
```

## Tech Stack

- Python, NumPy, pandas
- matplotlib, seaborn, Plotly
- HTML, CSS, JavaScript

## Usage

```bash
python -m pip install -r requirements.txt
python code/model.py
python -m http.server 8000 --directory web
```

Open `http://localhost:8000` for the static interface.

## License

Licensed under the MIT License. See [LICENSE.md](LICENSE.md).
