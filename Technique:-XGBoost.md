XGBoost is a popular implementation of gradient boosted trees, one of the most commonly used supervised machine learning algorithms.

# Gradient Boosting

Gradient boosting is a machine learning technique that combines an ensemble of poor-performing models into a single higher-performing model. This technique is typically applied to decision trees. There are three main elements involved:
1. A loss function to be optimised
2. A weak predictive model
3. An additive model to add the weak models to minimise the loss function

The benefits of using weak models (for example, a decision tree with only 3 levels) is that they are quicker to train and are better at avoiding overfitting. Further explanations are given in detail in ["The Strength of Weak Learnability" (Schapire, 1990)](http://rob.schapire.net/papers/strengthofweak.pdf).

We add each of our weak models to an additive model one at a time, evaluating against a loss function at each step. Each time we evaluate against the loss function we use gradient descent to choose the next model to add. We want to add a model which decreases the result of the loss function.

We continue to add weak models until we have reached a fixed number or we cannot minimise the loss function any more.

# XGBoost

XGBoost stands for "Extreme Gradient Boosting", and is an implementation of gradient boosted trees which uses regularisation to control overfitting. There are also a number of optimisations within XGBoost which help with training time and memory utilisation.

There are other gradient boosting implementations that could be considered such as [LightGBM](https://lightgbm.readthedocs.io/en/v3.3.2/) and [CatBoost](https://catboost.ai/).

# Hyperparameters

Hyperparameters are model parameters that are externally set to control the training process, as opposed to parameters that are learnt during the training process.

The following table explains some of the commonly used hyperparameters.

| Hyperparameter | Description |
| --- | --- |
| learning_rate | The shrinkage of weights of new features per update. A lower learning rate will therefore increase number of updates. |
| gamma | Minimum loss reduction required to make another partition on a tree. |
| max_depth | The maximum number of levels in each tree. Reducing this parameter reduces the chance of overfitting. |
| min_child_weight | The minimum weight (or number of samples) needed in a child node. A higher number will reduce model complexity. |
| subsample | The proportion of the training set to sample before creating trees. Sampling can reduce overfitting. |
| alpha | L1 regularisation term. |
| lambda | L2 regularisation term. |

More detail on the XGBoost hyperparameters can be found in the [documentation](https://xgboost.readthedocs.io/en/stable/parameter.html).

# Further Reading
 - [XGBoost Documentation](https://xgboost.readthedocs.io/en/stable/index.html)
 - [A Gentle Introduction to the Gradient Boosting Algorithm for Machine Learning](https://machinelearningmastery.com/gentle-introduction-gradient-boosting-algorithm-machine-learning/)