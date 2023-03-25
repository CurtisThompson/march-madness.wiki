# 1. Create Python Environment

Create the Python environment by running the following command:
```
conda env create --name march-madness-2023 --file ./env/environment.yaml
```
If you have already created the environment and need to update it, run the following command:
```
conda env update --name march-madness-2023 --file ./env/environment.yaml
```

There is an occassional issue with conda where it takes a long time to solve the environment. If conda takes more than 15 minutes to solve the environment then it is recommended to update the conda solver by following the instructions from the [Anaconda blog](https://www.anaconda.com/blog/a-faster-conda-for-a-growing-community).

# 2. Download API Keys

Download API keys for Kaggle. To do this you will need an account on [Kaggle](https://www.kaggle.com/). You then need to go to the `Account` section of your profile page to download your Kaggle keys.

It is recommended to follow the [instructions on the Kaggle website](https://www.kaggle.com/docs/api#getting-started-installation-&-authentication) as they will be kept up-to-date on the process.

# 3. Accept Competition Rules

To download data from Kaggle (required for the project) and to upload final prediction back to Kaggle (optional) then you will need to accept the competition rules for one of the March Madness Kaggle competitions. You can do this on the `Data` page of the chosen competition.

The code has been tested with the [2023 competition](https://www.kaggle.com/competitions/march-machine-learning-mania-2023), however it is recommended to run the code with the latest competition.

# 4. Run The Pipeline

Run the ```./run_pipeline.py``` Python file.

This script will build your data directory structure, download and process all datasets, and build a complete model.

See the `./config/config.yaml` configuration file for more parameter to modify the pipeline without editing any code.