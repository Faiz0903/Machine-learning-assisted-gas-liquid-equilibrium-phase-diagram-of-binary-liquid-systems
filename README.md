# Machine Learning-Assisted Vapor–Liquid Equilibrium Phase Diagram of Binary Liquid Systems

This repository provides the data and Jupyter notebooks for screening experimental vapor–liquid equilibrium (VLE) data and predicting vapor-phase concentrations for the ethanol/n-propanol system using kernel ridge regression (KRR).

## Python environment

The notebooks were developed using Python 3.13.9. The required package versions are listed below:

| Package | Version |
| --- | --- |
| matplotlib | 3.10.6 |
| numpy | 2.3.5 |
| openpyxl | 3.1.5 |
| pandas | 2.3.3 |
| scikit-learn | 1.7.2 |
| scipy | 1.16.3 |

Install the required packages:

```bash
pip install matplotlib==3.10.6 numpy==2.3.5 openpyxl==3.1.5 pandas==2.3.3 scikit-learn==1.7.2 scipy==1.16.3
```

## Files and their functions

| File | Type | Description |
| --- | --- | --- |
| `ML_data.xlsx` | Input | Original experimental VLE data used for thermodynamic consistency screening. |
| `data screening.ipynb` | Notebook | Reads the original VLE measurements, screens each student group of six consecutive data points using the thermodynamic consistency test, and repeats the test on the combined retained data. If the combined mixture data pass the test, two pure-component data points are added to form the training dataset, which is saved as `data.xlsx`. |
| `data.xlsx` | Output of data screening; input for model training | Screened VLE dataset with two pure-component data points. A copy is provided for direct use in `ML.ipynb`. |
| `experiment.xlsx` | Input | Example experimental data file. Replace the temperature and liquid-phase concentration values with newly measured values for prediction. |
| `ML.ipynb` | Notebook | Trains ML models to predict vapor-phase concentrations. |
| `outputs/vapor_data.xlsx` | Output | Contains vapor-phase concentrations predicted by the models and their mean values. |
| `outputs/final_data.xlsx` | Output | Newly measured temperatures and liquid-phase concentrations combined with the mean predicted vapor-phase concentrations. |

## Running the notebooks

**Important: Working directory and file locations.** Both notebooks use `os.getcwd()` to obtain the current working directory and `os.path.join()` to construct file paths. To ensure that the files can be accessed correctly, the current working directory must be the same as the directory containing the Jupyter notebooks and the Excel input files provided in this repository. Before running either notebook, place both notebooks and all Excel input files provided in this repository in the same project directory, keeping the filenames listed above unchanged. Start Jupyter Notebook from this directory, open the notebook, and verify the Python working directory by running:

```python
import os
print(os.getcwd())
```

The displayed path must match the project directory containing the notebooks and the Excel input files provided in this repository. If it does not, change the kernel's working directory to the project directory before running the first data-loading cell (for example, using `os.chdir()` with the correct local directory path). The screening notebook saves `data.xlsx` in this project directory, and the ML notebook creates an `outputs/` subdirectory for prediction results. No machine-specific absolute paths are required in the supplied notebooks.

1. **Run `data screening.ipynb`.** The notebook reads the original VLE data from `ML_data.xlsx` and calculates the activity coefficients of ethanol and n-propanol. Since each student group collected six VLE data points, it performs the thermodynamic consistency test on each group of six consecutive data points, retaining only groups with |D| ≤ 0.05. The retained groups are combined and subjected to another thermodynamic consistency test as a single dataset. After the combined mixture data pass the test, two pure-component data points are added, and the resulting training dataset is saved as `data.xlsx` in the project directory. The pure-component data points are not included in the screening tests.
2. **Prepare `experiment.xlsx`.** Enter the newly measured boiling point temperatures (K) and liquid-phase mole fractions of n-propanol (0–1) in the columns `Temperature` and `Liquid phase concentration`. Keep these column names unchanged. Clear the example values in the `Vapor phase concentration` column, if present, while retaining the column header. Vapor-phase concentration is not required as a model input.
3. **Run `ML.ipynb`.** The notebook reads `data.xlsx`, trains ML models using different random seeds, selects hyperparameters by cross-validation grid search, reports training and test RMSE and R², and displays measured-versus-predicted scatter plots. It then reads `experiment.xlsx`, predicts vapor-phase mole fractions of n-propanol, and calculates the mean of the model predictions. The notebook automatically creates the `outputs/` directory and saves `vapor_data.xlsx` and `final_data.xlsx` inside it.

If the supplied `data.xlsx` is used directly for model training, there is no need to rerun `data screening.ipynb`.
