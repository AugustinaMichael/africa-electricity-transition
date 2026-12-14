# Powering Africa: Electricity Generation and the Clean-Energy Transition (2000–2025)

How is Africa generating its electricity, which countries are moving to renewables, and where does Nigeria stand? This project analyses 25 years of electricity data for all 54 African countries. It uses K-Means clustering to group countries into electricity profiles and linear regression to measure how far each country's electricity use is from what its income would predict.

![Africa electricity generation by source](africa_generation_mix.png)

## Key findings

- **Africa's electricity is still about three-quarters fossil fuel.** Fossil fuels supplied 79.6% of generation in 2000 and 74.5% in 2024. Solar (3.7%) and wind (2.9%) together grew from almost nothing to about 6.6% of generation since 2010.
- **Nigeria generates 161 kWh per person** (2024), ranking 32nd of 51 African countries with data and below the African median of 249 kWh.
- **Nigeria's renewables share has barely moved:** 24.4% in 2010 and 25.0% in 2024. Over the same period Uganda, Kenya (+17 points) and South Africa (+12 points) moved fastest, while Ghana, Congo and Mali fell back by roughly 30 points or more as fossil generation grew faster than renewables.
- **Four electricity profiles emerge** from clustering: renewables-led (mostly hydro, e.g. Ethiopia, Kenya, Zambia), gas-powered (e.g. Nigeria, Egypt, Algeria, Ghana), coal-heavy (e.g. South Africa, Morocco) and small mixed oil and diesel systems (e.g. Chad, Niger, Mali).
- **Electricity use follows income closely** (R² = 0.73 across 50 countries): a 10% rise in income per person goes with about 13% more electricity per person.
- **Nigeria has one of the largest supply gaps on the continent.** It uses about 67% less grid electricity per person than countries at its income level (about 170 kWh against an expected 509 kWh, 2022). Only Chad, Sierra Leone and Guinea-Bissau sit as far below the trend.

## Methods

| Step | What was done |
|---|---|
| Data preparation | Filtered the Our World in Data energy dataset to the 54 African countries by ISO code, checked missing values, and used 2024 as the latest complete year (GDP to 2022) |
| Exploratory analysis | Generation mix over time, electricity per person, change in renewables share since 2010 |
| Clustering | K-Means on standardised features (log kWh per person, renewables, gas and coal shares, carbon intensity). k = 4 chosen by the highest silhouette score (0.47); PCA used to visualise the clusters |
| Regression | Linear regression of log electricity per person on log GDP per person; residuals show which countries sit above or below the income trend |

| Electricity profiles (K-Means) | Income vs electricity per person |
|---|---|
| ![Clusters](country_clusters.png) | ![Regression](income_vs_electricity.png) |

| Electricity per person, 2024 | Change in renewables share, 2010–2024 |
|---|---|
| ![Per capita](per_capita_electricity.png) | ![Renewables change](renewables_change.png) |

## Limitations

- Generation per person measures grid electricity produced, not household access or reliability. Private diesel and petrol generators, which supply a large share of Nigeria's power, are mostly not captured, so Nigeria's real consumption is higher than shown.
- Some small countries have estimated or incomplete recent data.
- Clustering uses one year, so it shows where countries are now, not where they are heading.
- The regression shows a cross-country relationship, not cause and effect.

## Related project

[Nigeria Electricity Access: From Data to Decision (2013–2019)](https://github.com/AugustinaMichael/nigeria-electricity-access-analysis) looks at the household side of the same problem: which Nigerian communities lack access and what predicts it.

## Tools

Python (pandas, NumPy, Matplotlib, Seaborn, scikit-learn: KMeans, PCA, LinearRegression), Jupyter Notebook

## How to run

```
pip install -r requirements.txt
jupyter notebook africa_electricity_analysis.ipynb
```

## Project files

| File | Contents |
|---|---|
| `africa_electricity_analysis.ipynb` | Full analysis with outputs: data preparation, EDA, clustering and regression |
| `owid-energy-data.csv` | Our World in Data energy dataset used in the analysis |
| `*.png` | Charts used in this README |
| `requirements.txt` | Python packages needed to run the notebook |

## Data source

Our World in Data, Energy dataset (github.com/owid/energy-data), compiled from Ember, the Energy Institute Statistical Review of World Energy and the U.S. Energy Information Administration.

## Author

**Augustina Michael Akpan**, Data Scientist
Email: augustinamichaelakpan@gmail.com | GitHub: [AugustinaMichael](https://github.com/AugustinaMichael)
