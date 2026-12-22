# Carlos Gatón

### Junior Data Scientist | Applied Machine Learning & Predictive Modeling

MSc in Data Science with a background in Physics. I build reproducible data science workflows for predictive problems, from data preparation and statistical analysis to model evaluation and interpretation.

My portfolio includes clinical survival modeling, multistep time-series forecasting, a multi-label text-classification benchmark, and SQL analysis of e-commerce delivery and review data.

Based in Barcelona, Spain. Open to entry-level Data Scientist and Machine Learning Engineer opportunities in Barcelona or remotely.

[LinkedIn](https://www.linkedin.com/in/cgaton0)

## Currently building

### [NLP & LLM Text Intelligence](https://github.com/cgaton0/NLP-and-LLM-Text-Intelligence)

A reproducible benchmark for multi-label emotion classification using GoEmotions. The current version maps fine-grained labels to seven emotion categories and implements a TF-IDF and Logistic Regression baseline, with validation-based threshold selection and held-out test evaluation. Neural and pretrained language models are planned extensions.

## Featured projects

### [Deep Learning Weather Forecasting](https://github.com/cgaton0/deep-learning-weather-forecasting)

Built a modular pipeline to predict the next 24 hours of temperature from the previous 72 hours of multivariate weather observations.

- Implemented chronological data splits, train-only scaling, sliding-window generation, CNN–BiLSTM training, and global and horizon-level evaluation.
- Reported test RMSE of 3.94 °C, MAE of 3.04 °C, correlation of 0.906, and R² of 0.745.
- Evaluated forecast performance at each prediction horizon to assess how accuracy changed across the 24-hour forecast period.

`Python` `Pandas` `scikit-learn` `TensorFlow` `Keras`

### [TCGA-PAAD Survival Modeling](https://github.com/cgaton0/tcga-paad-survival-modeling)

Analyzed clinical data from 185 patients with pancreatic cancer to investigate prognostic factors and compare statistical and neural survival models.

- Integrated and prepared multiple clinical data sources; used Kaplan–Meier analysis, Cox regression, and a Cox-based neural model.
- Evaluated the neural model with five-fold cross-validation: mean C-index 0.5655, with fold scores from 0.4577 to 0.7161.
- Used SHAP to examine feature contributions. The repository includes the MSc thesis, notebooks, and model artifacts.

`Python` `Pandas` `Lifelines` `PyTorch` `PyCox` `SHAP`

### [Olist E-Commerce SQL Analysis](https://github.com/cgaton0/olist-ecommerce-sql-analysis)

Built a PostgreSQL analysis of delivery performance, customer reviews, product categories, and seller activity using the version-pinned Olist Brazilian E-Commerce dataset.

- Created raw and constrained core schemas, reusable analytical views, and data-quality checks for keys, relationships, values, and timestamp anomalies.
- Developed four analyses using CTEs, conditional aggregation, percentile calculations, and window functions for rolling metrics and rankings.
- Found that 62.36% of late-delivery orders had an average review score of 2 or lower, compared with 9.19% of early-delivery orders. This is a descriptive association, not evidence of causation.

`PostgreSQL`  `SQL`  `Python`  `KaggleHub`

## Technical toolkit

- **Programming and data:** Python, Pandas, NumPy, SQL
- **Machine learning:** scikit-learn, feature engineering, model evaluation
- **Deep learning:** PyTorch, TensorFlow, Keras
- **Methods:** survival analysis, time-series forecasting, multi-label text classification, SHAP
- **Workflow:** Git, Jupyter, YAML configuration, reproducible pipelines

## Education

**MSc in Data Science** — Universitat Oberta de Catalunya, completed February 2026  
**BSc in Physics** — Universitat de Barcelona
