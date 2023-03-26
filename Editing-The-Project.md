The notes below are provided to give you quick guidance on how to make changes to the project. It focuses on the most likely changes you might make regardless of whether you are contributing directly to this repository or forking your own repository.

# Before You Begin

Before you start making changes to the project you will need to follow the steps in [Project Set Up](./Project-Set-Up) to ensure that you have the correct Python environment and that you can ingest all the necessary data.

Once your environment is set up, we advise that you try running the whole pipeline by running `./run_pipeline.py`. You should also familiarise yourself with the the [configuration file as documented on the Wiki](./Configuration-File). There are a significant number of changes that can be made to the pipeline by editing the configuration file instead of the code such as model columns, tuning parameters, and Kaggle metadata. Always make changes in the configuration file instead of the code if the option is available.

# Ingesting New Data

To ingest new data, you will need to add a new Python file to `./src/ingestion/`. The file should have a publicly-accessible method (such as `run()`) which saves the data to `./data/`. You must then modify the `./run_pipeline.py` to import and call this run method with the other ingestion functions.

If you want to ingest Kaggle competition data (for example, for a new March Madness competition) then you do not need to do this. You can edit the Kaggle competition in the configuration file.

Once your data is ingested, you will need to extract features before they can be used in the models. See the below section on how to do this.

# Adding New Features

To add new features to the model, the data must have first been ingested. The features can then be added with the following steps.

1. Write code to calculate the features within `./src/etl/`. If the new features are related to existing features then add it to the same Python file, otherwise create a new file. The code should create a DataFrame that can be joined directly to the training/test dataset (usually joined on Season and TeamID), and that DataFrame should be saved to file. See existing ETL code for examples.

2. Within `./src/etl/add_features.py` write a function to join the features to a training/test DataFrame.

3. Call the previous function within the `build_training_set()` and `build_test_set()` functions in the same file.

4. If you want to use the features within a model, add the name of the features to the configuration file.

# Implementing New Models

The models used within the pipeline are all XGBClassifier models. A probability calibrator can also be fit around the model by setting calibration to True in the configuration file.

If you wish to add a new model (such as a logistic regressor or decision tree) then you can do so within `./src/model/evaluate.py`. Replace XGBClassifier with your model in the `build_model()` function. You will also need to add the hyperparameter search space to `tune_model_bayesian_optimisation()` if you intend to use model tuning.

Any added model must have a `fit(X, y)` method to train the model and a `predict_proba(X)` method which gives predicted values between 0 and 1 on the test dataset. Trained models are saved and loaded using the joblib package so there are no additional requirements for saving the new models.