Each ETL (Extract-Transform-Load) module is a distinct set of functions to calculate some features that can be used to train the final model. Therefore, if the final model is only being trained on a subset of features then only the corresponding ETL modules need to be run. Each module is described below.

Once each module has ran, a separate Python script is run to combine the features into training and testing datasets.

# ETL Modules

## Elo

**Data Inputs:** Kaggle
**Extra Parameters:** K Factor (integer)
**Output File Name:** elo.csv
**Output Features:** Season, TeamID, Elo

## Five Thirty Eight

**Data Inputs:** 538 Rankings, Kaggle
**Extra Parameters:** None
**Output File Name:** 538_rankings.csv
**Output Features:** Season, TeamID, Rating

## Gender

**Data Inputs:** Kaggle
**Extra Parameters:** None
**Output File Name:** genders.csv
**Output Features:** TeamID, Gender

## Seeds

**Data Inputs:** Kaggle
**Extra Parameters:** None
**Output File Name:** seeds.csv
**Output Features:** Season, TeamID, Seed

## Win Ratios

**Data Inputs:** Kaggle
**Extra Parameters:** None
**Output File Name:** win_ratios.csv
**Output Features:** Season, TeamID, Wins, Losses, PtsFor, PtsAgainst, WinRatio, PtsDiff, PtsForRatio

# Training and Test Datasets

...