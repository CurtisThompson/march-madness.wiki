The process for making predictions on the current March Madness year is rather simple because all of the main calculations have been completed in previous steps. Firstly, two main data objects are loaded in:

1. The Test Set. This dataset was calculated during the ETL stage with the `/src/etl/add_features.py` file. This includes all features that could be calculated during the ETL stage, not just the features used in the model. There is a row for each possible March Madness team match-up.

2. The Trained Models. These models were saved after running `/src/model/evaluate.py`. There is a separate model for men's predictions and women's predictions.

Once both of these objects are loaded in, the test dataset is subsetted to only include columns that were used in the training of the models. This subset is then passed through the models to get final predictions, which are saved back to file.

Final predictions can then be submitted to the Kaggle competition using `/src/submission/kaggle_submission.py` - which relies on the Kaggle API.