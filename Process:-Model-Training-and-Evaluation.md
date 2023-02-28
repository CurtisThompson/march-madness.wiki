The method for training and evaluating the generated models is similar to the methods used in most machine learning problems. Hyperparameter tuning is used to find the best hyperparameters for the model, alongside validation to get a good estimate of model performance.

The code for training and evaluation is all implemented within `\src\model\`.

# Validation Process

The validation process differs slightly from a typical classification or regression pipeline in that the batches are not selected at random (or stratified). We cannot use typical cross validation because that could mean evaluating 2020 tournament results using other 2020 tournament results. If our final models is going to predict future results then we need to evaluate it in a similar context.

Therefore we use a validation method similar to walk-forward evaluation found in time-series analysis. [Walk-forward validation is described in detail in Machine Learning Mastery](https://machinelearningmastery.com/backtest-machine-learning-models-time-series-forecasting/).

Our validation method is simple:
1. Train a model using data up to the end of the 2017 regular season.
2. Evaluate that model using the 2017 March Madness.
3. Train a new model using data up to the end of the 2018 regular season.
4. Evaluate that model using the 2018 March Madness.
5. Train a new model using data up to the end of the 2019 regular season.

And so on.

Therefore, when predicting the upcoming March Madness, we have a good estimate of how our final model will perform.

For each validation step (2017, 2018, 2019...) we calculate four metrics:

* Accuracy
* F1 Score
* Log-Loss
* Brier Score

When all validation steps are complete we take the average of each score. Therefore, we have four metrics to compare models. 

# Hyperparameter Tuning

We use [Bayesian Optimisation](https://distill.pub/2020/bayesian-optimization/) to find the optimal parameters for our model. At each step of the optimisation process we use the validation process to get the four metrics of those hyperparameters. We then optimise Brier score.

# Final Model Training

It is worth noting that the process described below is done separately for men's teams and women's teams. Since the men's and women's games are different, it makes sense to build different models. This has been found to improve overall performance.

Our final model is always an [XGBoost classifier](https://xgboost.readthedocs.io/en/stable/).

We perform hyperparameter tuning to find the optimal:

* Max depth
* Gamma value
* Number of estimators
* Learning rate

Once we have found the optimal hyperparameters we run the validation process one more time to confirm the validation metrics.

We then train a final model using all data up to the current point, and save the model.