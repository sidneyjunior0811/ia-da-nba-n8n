# Machine Learning

This folder contains the NBA game score prediction pipeline developed with Python and XGBoost.

## Overview

The pipeline uses historical NBA data stored in SQL Server to train two regression models:

- **Total Points:** predicts the combined score of both teams.
- **Point Differential:** predicts the score difference between home and away teams.

## Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- XGBoost
- SQL Server
- PyODBC

## Process

1. Retrieve historical NBA statistics from SQL Server.
2. Prepare the dataset and generate historical performance features.
3. Train and evaluate the prediction models using chronological data splitting.
4. Store game predictions in SQL Server (`TB_machine_learning`).
