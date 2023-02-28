Each ETL (Extract-Transform-Load) module is a distinct set of functions to calculate some features that can be used to train the final model. Therefore, if the final model is only being trained on a subset of features then only the corresponding ETL modules need to be run. Each module is described below.

Once each module has ran, a separate Python script is run to combine the features into training and testing datasets.

# ETL Modules

## Clutch Games

**Data Inputs:** Kaggle  
**Extra Parameters:** Max Win Gap (integer)  
**Output File Name:** clutch_games.csv  
**Output Features:** Season, TeamID, ClutchWins, ClutchLosses, ClutchRatio

A clutch game is essentially a close game with a lot of pressure on both teams. In the code we define this as either a game that goes to overtime or a game with a very close final score. This closeness is defined by the max win gap parameter, which defaults to 3.

Once we have filtered to only include clutch games, we can calculate how often each team wins or loses clutch games.

## Elo

**Data Inputs:** Kaggle  
**Extra Parameters:** K Factor (integer)  
**Output File Name:** elo.csv  
**Output Features:** Season, TeamID, Elo

The Elo module computes the Elo score of each team prior to March Madness for each season. Matches up to and including Selection Sunday are counted.

The module uses a default K factor of 32, however this can be modified. 

## Five Thirty Eight

**Data Inputs:** 538 Rankings, Kaggle  
**Extra Parameters:** None  
**Output File Name:** 538_rankings.csv  
**Output Features:** Season, TeamID, Rating

The Five Thirty Eight module maps the yearly 538 rankings to the TeamIDs found in the Kaggle datasets. It achieves this by using the alternate spelling files for men's and women's teams from Kaggle. Currently this method maps all teams successfully; fuzzy matching can be considered in the future if the current method fails.

## Gender

**Data Inputs:** Kaggle  
**Extra Parameters:** None  
**Output File Name:** genders.csv  
**Output Features:** TeamID, Gender

The purpose of the gender module is to compile a singular look-up table which shows whether each team plays on the MNCAA or WNCAA circuit, i.e. whether the team is a men's or women's team. This can be used as a feature for the model, or to separate data for different men's and women's models.

## Seeds

**Data Inputs:** Kaggle  
**Extra Parameters:** None  
**Output File Name:** seeds.csv  
**Output Features:** Season, TeamID, Seed

The seed module extracts the seeding of each team for March Madness.

The data from Kaggle contains a 3 or 4 character identifier for the seed. The first character is a letter containing the team's region. The second and third characters are the numerical seeding. The fourth character is optional, but indicates that the team qualified through the play-in (and so will be seeded 16th). Only the numerical seed (characters 2 and 3) are extracted.

## Win Ratios

**Data Inputs:** Kaggle  
**Extra Parameters:** None  
**Output File Name:** win_ratios.csv  
**Output Features:** Season, TeamID, Wins, Losses, PtsFor, PtsAgainst, WinRatio, PtsDiff, PtsForRatio

The win ratios module calculates team statistics for each team up to the end of each regular season; matches that occur during March Madness (as either part of the tournament itself or a secondary tournament) are not included. Most generated features are simple aggregations such as sums, counts, or means.

# Training and Test Datasets

The training set is a list of every March Madness game since 1985 with the features calculated for both teams.

The test set contains all possible team match-ups for the upcoming March Madness in 2023.