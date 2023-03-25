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

## Form

**Data Inputs:** Kaggle  
**Extra Parameters:** Form Game Window (Integer), Form Game Similar (Integer)  
**Output File Name:** team_form.csv  
**Output Features:** Season, TeamID, G1, G2, G3, G4, G5, FormHarmonic, FormUniform

The form module converts the recent form of a team into numeric values. Features G1, G2, G3, G4, and G5 are binary features which represent whether the nth most recent game was a win (i.e. G1 is a binary feature showing whether the most recent game was a win). FormHarmonic and FormUniform are numeric values between 0 and 1, where 1 indicates the team is in perfect form.

The form game window parameter is how many games are represented in the FormHarmonic and FormUniform features. The form game similar parameter is how many recent games take the same weighting in the FormHarmonic feature.

The FormHarmonic feature is calculated by using the harmonic series; however terms are positive if the game was won and negative if the game was lost. It is then normalised.

## Gender

**Data Inputs:** Kaggle  
**Extra Parameters:** None  
**Output File Name:** genders.csv  
**Output Features:** TeamID, Gender

The purpose of the gender module is to compile a singular look-up table which shows whether each team plays on the MNCAA or WNCAA circuit, i.e. whether the team is a men's or women's team. This can be used as a feature for the model, or to separate data for different men's and women's models.

## Massey

**Data Inputs:** Kaggle  
**Extra Parameters:** None  
**Output File Name:** massey.csv  
**Output Features:** Season, TeamID, MasseyMedian, MasseyMean, MasseyStd

The Massey module calculates the median, mean, and standard deviation of Massey Ordinals for each team per season.

## Seeds

**Data Inputs:** Kaggle  
**Extra Parameters:** None  
**Output File Name:** seeds.csv  
**Output Features:** Season, TeamID, Seed

The seed module extracts the seeding of each team for March Madness.

The data from Kaggle contains a 3 or 4 character identifier for the seed. The first character is a letter containing the team's region. The second and third characters are the numerical seeding. The fourth character is optional, but indicates that the team qualified through the play-in (and so will be seeded 16th). Only the numerical seed (characters 2 and 3) are extracted.

## Tournament Rounds

**Data Inputs:** Kaggle  
**Extra Parameters:** None  
**Output File Name:** tournament_rounds.csv  
**Output Features:** Season, TeamA, TeamB, Round

The tournament rounds module calculates the earliest possible round where two teams will meet in March Madness. By using the tournament seedings, this can be calculated for every possible combination of teams before the tournament begins. Teams not found in the output file do not have a seeding so are presumed to not be in the tournament.

## Win Ratios

**Data Inputs:** Kaggle  
**Extra Parameters:** None  
**Output File Name:** win_ratios.csv  
**Output Features:** Season, TeamID, Wins, Losses, PtsFor, PtsAgainst, WinRatio, PtsDiff, PtsForRatio

The win ratios module calculates team statistics for each team up to the end of each regular season; matches that occur during March Madness (as either part of the tournament itself or a secondary tournament) are not included. Most generated features are simple aggregations such as sums, counts, or means.

# Training and Test Datasets

The training set is a list of every March Madness game since 1985 with the features calculated for both teams.

The test set contains all possible team match-ups for the upcoming March Madness in 2023.