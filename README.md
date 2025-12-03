Olympic Medal Prediction

Overview

This small project demonstrates a simple linear regression model to predict the number of medals a country/team might win at the Olympics based on two predictors:
- athletes: number of athletes the team sends
- prev_medals: number of medals the team previously won

Files

- `ML_the_Olympics.ipynb` - Jupyter notebook showing the full exploratory analysis, model training, evaluation, and an interactive widget to run single predictions.
- `teams.csv` - dataset used in the notebook.

Requirements

The notebook uses the following Python packages. Install them in a virtual environment before running:

- pandas
- scikit-learn
- seaborn
- numpy
- ipywidgets

On Windows + PowerShell run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Running the project

Option A — Run the notebook (recommended)

Open `ML_the_Olympics.ipynb` in Jupyter or VS Code and run the cells in order. Note: there's an interactive widget cell and a cell that calls `predict_medals`; ensure the cell that defines `predict_medals` runs before any cells that call it. If you see a NameError for `predict_medals`, restart the kernel and run cells top-to-bottom (or run the cell defining the function first).

Option B — Run the script

If `ml_the_olympics.py` exists and contains the runnable script, you can run:

```powershell
python ml_the_olympics.py
```

Troubleshooting

- NameError: predict_medals — The notebook contains a cell with `predicted = predict_medals(...)`; if the function hasn't been defined yet, run/reorder cells so the function cell runs first.
- ipywidgets in VS Code — If the widgets don't display, install the notebook and Jupyter extensions and enable widgets support.

Next steps

- Add a test script to validate `predict_medals` behavior on a few known inputs.
- Convert the notebook code into a small package or script for headless execution.

Contact

If you need help running this project, tell me how you run (VS Code or Jupyter) and I'll provide exact commands and troubleshooting tips.
