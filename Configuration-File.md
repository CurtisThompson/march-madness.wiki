The configuration file can be used to modify pipeline parameters without modifying the code.

These parameters are read from the `config/config.yaml` file and then passed into the `run` function within `run_pipeline.py`. If you import the pipeline into another Python file then you will need to pass your own configuration file into the function or load the existing config file.

# Main Parameters

The tables below explain the configuration parameters. See the existing configuration file for the file structure.

|Parameter|Type|Description|
|---|---|---|
|random_state|Integer|A value that can be passed to random functions to make them deterministic.|
|current_year|Integer|The year which final predictions will be made on. Models will be trained on data before this year.|
|run_component|List|A list of each component, and whether to run them within the pipeline or not.|
|etl|List|A list of ETL parameters. See below.|
|model|List|A list of modelling parameters. See below.|
|kaggle|List|A list of parameters related to Kaggle competitions. See below.|

# Run Component Parameters

The table below explains parameters within the `run_component` list.

|Parameter|Type|Description|
|---|---|---|
|ingestion|Boolean|If True, then ingest data.|
|etl|Boolean|If True, then perform ETL.|
|etl_elo|Boolean|If True, then calculate the Elo feature. This will only run if etl is also True. Elo has been separated as it takes significantly longer to run.|
|training|Boolean|If True, then trains a model.|
|tuning|Boolean|If True, then tunes the trained model. This will only run if training is also True.|
|prediction|Boolean|If True, then uses the existing models to make match predictions.|
|submit_prediction|Boolean|If True, then submits saved predictions to the Kaggle competition.|
|importance|Boolean|If True, then calculates feature importance of trained models.|
|run_server|Boolean|If True, then runs a local Dash server to view match predictions and feature importance.|

# ETL Parameters

The table below explains parameters within the `etl` list.

|Parameter|Type|Description|
|---|---|---|
|elo_k_factor|Integer|K Factor used when calculating Elo features.|
|clutch_score_gap_max|Integer|The maximum score gap in a match for it to be considered a clutch match.|
|538_start_year|Integer|The first year of 538 ratings to ingest and use. Must be greater than or equal to 2016.|
|538_end_year|Integer|The final year of 538 ratings to ingest and use. Must be less than or equal to the current year.|
|form_game_window|Integer|The number of games to use in recent form feature calculations.|
|form_game_similar|Integer|The number of games that take the same weighting in harmonic form calculations.|
|mens_training_start_year|Integer|The first year of data for training the mens model.|
|womens_training_start_year|Integer|The first year of data for training the womens model.|

# Model Parameters

The table below explains parameters within the `model` list.

|Parameter|Type|Description|
|---|---|---|
|mens_columns|List|Columns to use in the mens model.|
|womens_columns|List|Columns to use in the womens model.|
|optimisation_iterations|Integer|The number of rounds of Bayesian optimisation tuning after initial rounds.|
|optimisation_initial|Integer|The number of initial rounds of tuning.|
|calibrate|Boolean|If True, then train a probability calibrator after training the main model.|
|calibration_size|Float|The proportion of the training set to use in calibration, between 0 and 1. The remaining training set is used to train the model.|

# Kaggle Parameters

The table below explains parameters within the `kaggle` list.

|Parameter|Type|Description|
|---|---|---|
|competition|String|The Kaggle competition to use for data ingestion and prediction submission.|
|submit_message|String|The private message to include with the Kaggle submission.|
|include_metric_in_message|Boolean|If True, then include the validation metric at the end of the submission message. Requires model training to have been performed during the pipeline.|