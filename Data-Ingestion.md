Data ingestion currently happens from two main sources; Kaggle and FiveThirtyEight.

# Kaggle

Kaggle is an online community for data science and machine learning. Kaggle regularly runs competitions where participants must build machine learning models for specific tasks. One of their yearly competitions is for March Madness (called March Machine Learning Mania), where they provide multiple datasets for participants to predict the outcomes of matches.

This repo pulls data from the [March Machine Learning Mania 2023](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/data) competition using the Kaggle API.

To use the API you need perform the following steps:
1. Register on the [Kaggle website](https://www.kaggle.com/).
2. Accept the competition rules for the [March Machine Learning Mania 2023](https://www.kaggle.com/competitions/march-machine-learning-mania-2023/) competition.
3. Download your Kaggle API keys from your profile and save them to your local machine.

For more information on using the Kaggle API or downloading your keys, please see the [Kaggle API documentation](https://www.kaggle.com/docs/api).

After performing the above steps you can run the Kaggle ingestion file to download the following datasets.

| Dataset      | Description |
| ----------- | ----------- |
| Cities.csv | Master list of cities where college games are played. |
| Conferences.csv | Division I conferences and descriptions since 1985. |
| MConferenceTourneyGames.csv | List of conference/tournament games since 2001. These games also occur in MRegularSeasonCompactResults.csv. |
| MGameCities.csv | A list of all men's games with the home city since 2009. |
| MMasseyOrdinals.csv | Multiple public rankings of men's teams since 2002. |
| MNCAATourneyCompactResults.csv | Game-by-game MNCAA tournament results since 1985. |
| MNCAATourneyDetailedResults.csv | Detailed statistics on every tournament game since 2002. |
| MNCAATourneySeedRoundSlots.csv | A representation of the men's bracket structure for each year. |
| MNCAATourneySeeds.csv | Seeds for all previous MNCAA tournaments. |
| MNCAATourneySlots.csv | The possible pairings of men's teams in the MNCAA tournament for each year, to calculate the bracket. |
| MRegularSeasonCompactResults.csv | Game-by-game results for men's matches since 1985. |
| MRegularSeasonDetailedResults.csv | Detailed statistics on every regular game since 2002. |
| MSeasons.csv | A list of seasons with season properties. |
| MSecondaryTourneyCompactResults.csv | Games that occurred in alternate tournaments to the main NCAA competition. |
| MSecondaryTourneyTeams.csv | Teams that participated in alternate tournaments to the main NCAA competition. |
| MTeamCoaches.csv | Head coaches of each team by season. |
| MTeamConferences.csv | The Division I conference teams for each season since 1985. |
| MTeamSpellings.csv | Alternate team names or spellings. |
| MTeams.csv | A list of men's college teams since 1985. |
| SampleSubmission2023.csv | Sample format of submission for the Kaggle competition, with every possible team match-up. |
| WGameCities.csv | A list of all women's games with the home city since 2009. |
| WNCAATourneyCompactResults.csv | Game-by-game WNCAA tournament results since 1985. |
| WNCAATourneyDetailedResults.csv | Detailed statistics on every tournament game since 2009. |
| WNCAATourneySeeds.csv | Seeds for all previous WNCAA tournaments. |
| WNCAATourneySlots.csv | The possible pairings of women's teams in the WNCAA tournament for each year, to calculate the bracket. |
| WRegularSeasonCompactResults.csv | Game-by-game results for women's matches since 1998. |
| WRegularSeasonDetailedResults.csv | Detailed statistics on every tournament game since 2009. |
| WSeasons.csv | A list of seasons with season properties. |
| WTeamConferences.csv | The Division I conference teams for each season since 1985. |
| WTeamSpellings.csv | Alternate team names or spellings. |
| WTeams.csv | A list of women's college teams since 1985. |

# FiveThirtyEight

FiveThirtyEight are an American polling and data analysis company that provide their own rankings of men's college basketball teams prior to the beginning of March Madness. They have been providing these rankings each year since 2016 and they are highly respected in the data analytics community.

Yearly rankings are downloaded from their website using their API.

FiveThirtyEight have a [detailed methodology section](https://fivethirtyeight.com/features/how-our-march-madness-predictions-work-2/) explaining how their rankings are calculated. It is essentially an ensemble of five public computer-generated ranking systems, FiveThirtyEight's own Elo ranking system, and two human-generated ranking systems.