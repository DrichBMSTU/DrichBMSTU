# Daniil Karpov

**Design Engineer, Loads and Aeroelasticity Department**  
Moscow, Russia · Open to remote work and relocation · [skripniklal@gmail.com](mailto:skripniklal@gmail.com)

I've spent over four years analyzing loads and aeroelasticity for civil aircraft at Ilyushin and Yakovlev. I use IMAD to calculate flight loads, study flutter and assess aeroelastic stability with the flight control system in the loop. I also model landing gear assemblies for drop tests and simulate landing cases specified in Russia's Federal Aviation Regulations.

I'm interested in **scientific machine learning and engineering data science**, especially estimating structural loads from sensor data.

## [Reconstructing wing loads from flight-test data](https://github.com/DrichBMSTU/wing-loads-reconstruction)

I used about 1.27 million flight-test samples to estimate the bending moment at one wing section. To prevent data leakage, I kept each group of recordings entirely in the training or test set.

Across four held-out groups, CatBoost reduced mean RMSE by **54.1%** compared with ridge regression. At the instant of peak load, CatBoost underestimated the bending moment in all four groups. The shortfall averaged **2.55%** of each group's measured maximum and reached **5.49%** in group B.

[![CatBoost had lower RMSE than ridge regression in every test group. Errors at the measured peak as a percentage of each group's measured maximum were −0.90% in A, −5.49% in B, −0.45% in C and −3.37% in D.](assets/wing-loads.png)](https://github.com/DrichBMSTU/wing-loads-reconstruction/blob/main/study/results.json)

[Case study](https://github.com/DrichBMSTU/wing-loads-reconstruction/blob/main/case_study.ipynb) · [Python package](https://github.com/DrichBMSTU/wing-loads-reconstruction/tree/main/wingloads) · [Tests](https://github.com/DrichBMSTU/wing-loads-reconstruction/tree/main/tests) · [Run the demo with synthetic data](https://github.com/DrichBMSTU/wing-loads-reconstruction#reproduce-the-analysis)

## Talks and conference abstracts

**[Strength of Aircraft Structures 2026](https://conf.tsagi.ru/)** · TsAGI, Zhukovsky · December 10, 2026  
I presented *Reconstructing Wing Bending Moment from Flight Parameters Using Machine Learning*.

**[47th Korolev Readings](https://library.bmstu.ru/Catalog/Details/577671)** · Moscow · January 2023  
I co-authored *Capabilities of the VGU-4 High-Frequency Induction Plasmatron for Simulating Aerodynamic Heating of the Orion Spacecraft* (book of abstracts, vol. 1, pp. 354–355).

## Education and tools

**Bauman Moscow State Technical University** · 2024  
Specialist Diploma with Honors in Design, Manufacture and Operation of Rockets and Rocket-Space Systems. Unweighted average grade of **4.85/5** across 52 graded entries.

**Yandex Practicum** · Expected March 2027<br>
I'm completing the extended Data Science program offered by Yandex, the company that developed [CatBoost](https://catboost.ai/).

**Engineering** · IMAD, Simcenter Amesim, Mathcad  
**Data science** · Python, pandas, scikit-learn, CatBoost, PostgreSQL

## Selected coursework

| Project | Test results |
| --- | --- |
| [Hourly bike rentals](https://github.com/DrichBMSTU/Demand-forecasting_kNN_Decision-tree) | A decision tree cut mean absolute error from 313 to 206 bikes per hour. |
| [Ad click probabilities](https://github.com/DrichBMSTU/ad-click-ctr-prediction) | Logistic regression and a calibrated SVM both achieved a Brier score of 0.125. Logistic regression ranked clicks more accurately. |
| [Age group classification](https://github.com/DrichBMSTU/multiclass_classification) | A support vector classifier reached 0.889 macro F1 across five age groups. |
