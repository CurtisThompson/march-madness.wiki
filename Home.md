Welcome to the March Madness wiki!

These pages document the source code and process for the march madness repository as well as some of the data science techniques used.

# Contents

1. [Project Set Up](./Project-Set-Up)

2. [Configuration File](./Configuration-File)

3. [Editing The Project](./Editing-The-Project)

4. [Background](./Background)

5. [Pipeline Processes](./Process)

6. [Data Science Techniques](./Technique)

# Overview

The purpose of this project is to predict the results of matches in the annual March Madness basketball tournaments. There are two straight knock-out tournaments for college basketball teams, one for men and one for women. Each contains 68 teams. [See the background pages](./Background) for more information on the tournaments.

The project was inspired by the annual Kaggle competition that runs alongside the basketball tournaments. As such, this project uses a lot of Kaggle data, and it is also possible to submit predictions back to the Kaggle competition. As well as Kaggle data, the project also uses team ranking data from Five Thirty Eight.

Data is ingested from these two sources, cleaned, processed, and used to train machine learning models that predict the results of each game. Separate models are trained for men's matches and women's matches. Feature importances of the models are also calculated and displayed in a Dash dashboard to give further understanding of how the models work.

See the image below for the full flow of data in the project during the 2023 tournament.

![Flow_2023](https://user-images.githubusercontent.com/16989865/228359984-42a90142-7c5a-43be-96fc-522965cbdef2.png)

The project has been designed so that all major parameters can be changed without making edits to the code. This is done through a YAML config file. Essentially, the parameters in this config file act as global variables throughout the project. Descriptions of the parameters can be found on the [configuration file page](./Configuration-File) and include parameters such as model columns, Kaggle metadata, and feature parameters.

The complete model predictions and test features are fed into a dashboard along with SHAP values to help understand how predictions were made by the models. This dashboard is built using the Dash Python package, and is run on a local server after the main pipeline completes.

See the image below for how data is displayed to the end user. After the user selects a team match-up the win probabilities, key features, and SHAP values are displayed in an easy-to-understand format.

![dashboard](https://user-images.githubusercontent.com/16989865/228363926-4197ce63-de7b-46ad-a677-0897c800119d.png)

A 2023 tournament solution was submitted to the annual Kaggle competition. Details on how the project can be modified for future tournaments is given on the [Editing The Project page](./Editing-The-Project).

As well as building a complete end-to-end pipeline, efforts have been made to document the data science techniques used in the project. These can be seen on the [Data Science Techniques pages](./Technique).