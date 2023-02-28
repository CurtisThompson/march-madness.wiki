The [Elo rating system](https://en.wikipedia.org/wiki/Elo_rating_system) is a method for calculating the relative skill of different players or teams in zero-sum games. It was originally developed by Arpad Elo for the game of chess, but has since been applied to a variety of games such as football, basketball, esports, and board games.

# Calculating Elo Rating

The basic method for calculating Elo is the same in all sports, however there are some parameters that can be changed (these are explained in the Understanding section).

The Elo rating of two competing teams, $A$ and $B$, will change after each game. They will both have an initial rating which we will call $R_A$ and $R_B$.

Firstly we need to calculate the expected score for $A$:
1. Take the difference of ratings: $R_B - R_A$
2. Find the ratio of the difference and 400: $R_B - R_A \over 400$
3. Find the value of 10 raised to this ratio: $10 ^ {R_B - R_A \over 400}$
4. Add 1 to this power
5. Find the multiplicative inverse of the number

This gives the expected score of $A$ as:

$$ E_A = { 1 \over 1 + 10^{{R_B-R_A \over 400}}} $$

Then, to get the new rating of A after the game we solve the equation:

$$ R_{A,new} = R_A + K(S_A - E_A) $$

where $S_A$ is 1 for a win and 0 for a loss (some systems use 0.5 for a draw), and $K$ is the K-factor parameter, which usually defaults to 32.

We can perform the same calculations to get the new rating for $B$.

These calculations are run after each game, giving us up-to-date rating values for every team.

For more information on these calculations, see the [Omni Calculator](https://www.omnicalculator.com/sports/elo).

# Understanding Elo Rating Parameters

There are several coefficients and parameters that go into calculating Elo ratings.

* $400$, the ratio coefficient. A player with a 400 rating advantage is 10 times more likely to win than lose. The number is arbitrary so can be changed. A larger value will give a wider range of ratings, while a lower value will give a smaller range of values.

* $K$, the K-factor. It determines how much a result can change a rating. A higher value means that ratings will be more fluctuous, while a lower K-factor means ratings will be more stable. The default value is 32, but common values range from 10 to 64. In some rating systems the K-factor can also change depending on circumstances, for example a game between two very highly ranked players might have a lower K-factor.

* $S_A$ and $S_B$, the scores. As the Elo rating system relies on zero-sum games, these scores must be opposites. That is to say that they must be between 0 and 1, and they must add up to 1. It is common to just set these at 1 for a win and 0 for a loss.

It is also worth noting that with games where players cannot draw, $E_A$ becomes the probability of player $A$ winning the game. This value is often more importance than the rating itself.