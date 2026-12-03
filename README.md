# Effective polycentric employment configurations for lower urban commuting emissions

## Results supported by this package

The city-level data and notebook support the main article’s Table 1, Figs. 2–3, and the box plots and scatter plots in Fig. 4. The maps in Figs. 1 and 4 were produced in a separate ArcGIS Pro 3.0.2 workflow.

The city-level aggregated data supporting this study are provided in [data/city_data.csv](data/city_data.csv). The raw location-based service (LBS) data and the spatial datasets derived directly from them are covered by a data-use agreement that restricts redistribution.

## System requirements

**Use Python 3.14.5 with the following package versions**, as pinned in `code/requirements.txt`.

```text
numpy==2.5.3
pandas==3.0.6
scipy==1.18.1
statsmodels==0.15.0
scikit-learn==1.9.1
xgboost==3.4.1
optuna==5.0.0
matplotlib==3.11.2
threadpoolctl==3.7.0
jupyterlab==4.6.6
ipykernel==7.4.0
ipython==9.18.1
matplotlib-inline==0.2.2
tqdm==4.70.1
```

Library versions can affect numerical results, SHAP values and figure rendering, even with the same data, seeds and hyperparameters.

## Computing basic results

1. **Set up the environment.** From the extracted `data and code` folder, install the dependencies in a Python 3.14.5 environment and start JupyterLab:

   ```sh
   python -m pip install -r code/requirements.txt
   python -m jupyter lab
   ```

2. **Load the city data.** Open `code/analysis_code.ipynb`, select the same Python environment, and run the cells in order. The notebook reads `data/city_data.csv`, containing predictors, commuting distances, populations and daily emissions for 318 cities. Variable definitions and units are in `data/data_dictionary.csv`. Keep the original row order to reproduce the train/test splits and match each split to its saved hyperparameters.

3. **Compute descriptive statistics and VIFs.** The first sections summarize the city-level variables and calculate variance inflation factors for the predictors in OLS Model 4.

4. **Estimate OLS models (Table 1).** The notebook fits four specifications and displays all coefficients, including controls and intercepts, with HC3 standard errors and two-sided P values to four decimal places.

5. **Fit XGBoost models.** With `RETUNE = False`, the notebook refits 100 models using the split-specific hyperparameters and boosting-round counts saved in `code/settings/selected_parameters.csv`. These settings were selected from 100 Optuna trials per split by minimizing mean five-fold validation RMSE using only the training cities. Held-out R², RMSE and MAE are then reported. Set `RETUNE = True` to repeat this search, allowing up to 2,000 boosting rounds per trial and stopping early after 50 consecutive rounds without improvement in mean five-fold validation RMSE.

6. **Generate SHAP plots (Figs. 2–3).** The next sections plot SHAP dependence curves, the joint prediction surface, and results by population tercile using all 100 fitted models. Mean curves and the joint surface average results across the 100 models; group importance averages absolute SHAP contributions over cities within each population tercile and all 100 models.

7. **Compute emission-reduction scenarios (Fig. 4).** The final section calculates city-level savings, displays the scenario summary and box plots, and compares spatial restructuring with the electrification benchmark. See the manuscript for the detailed scenario designs. For each scenario, we calculated aggregate commuting-emission reductions relative to baseline emissions in the adjusted cities, all 318 sample cities and the 1,892 units in the nationwide coverage.
