Bayesian Optimisation is a statistical technique for global optimisation of black-box functions. It is popularly used in data science to find optimal hyperparameters by treating machine learning models as black-boxes.

# What Is Bayesian Optimisation?

The descriptions and examples below are heavily based upon those given by [Machine Learning Mastery](https://machinelearningmastery.com/what-is-bayesian-optimization/). Look at their explanation for more detail.

Bayesian Optimisation uses Bayes Theorem to direct the search for the minimum or maximum of an objective function:

$$ P(A|B) = P(B|A) * {P(A) \over P(B)} $$

We can simplify this equation by removing the normalising value of $P(B)$. We can do this as we are not calculating a specific probability, but optimising a function.

$$ P(A|B) = P(B|A) * P(A) $$

In statistical terms, we can refer to these three values as:

$$ posterior = likelihood * prior $$

These terms are the basis of our technique. We can devise specific samples ${x_1, x_2, ..., x_n}$ and evaluate them using an objective function $f(x)$ that returns the outcome (or cost). These samples and their outcomes collectively define our data $D$, and is used to define our prior. The likelihood is the probability of observing the data given the function $P(D|f)$. We now have:

$$ P(f|D) = P(D|f) * P(f) $$

The posterior represents everything we know about the objective function, it gives us an estimate of this function. We call it the surrogate function.

The surrogate function can be used to direct future sampling, and this is done using an acquisition function. The acquisition function directs us to the area of the search space which is most likely to pay off, selecting samples by optimising the conditional probability of locations.

Once we have new samples, we can evaluate them using the objective function and add them to $D$. By updating our data, we are also updating our posterior. This is repeated until a suitable solution is found.

Algorithmically, we are state this process as:
1. Select a sample by optimising the acquisition function
2. Evaluate the sample using the objective function
3. Update the data and the surrogate function (posterior)
4. Repeat

# In The Context Of Hyperparameter Tuning

We have several terms from the explanation of Bayesian optimisation that we must now map to our hyperparameter tuning.

The first is the **search space**. Our search space is the set of hyperparameters that we want to optimise with and the values that they can take. An individual **sample** is therefore one possible combination of hyperparameter values.

Our **objective function** is used to evaluate our hyperparameters. This is our machine learning model combined with a loss or score function such as accuracy, log loss, or F1 score. We use whichever loss function is most appropriate for our challenge.

The **surrogate function** and **acquisition function** guide the sampling. There are many different algorithms that can be used such as Tree Parzen Estimator, Gaussian Processes, or Random Forest Regression. The specific algorithm used in a Python implementation depends on the package used.

# Further Reading

 - ["How to Implement Bayesian Optimization from Scratch in Python", Machine Learning Mastery](https://machinelearningmastery.com/what-is-bayesian-optimization/)
 - ["A Tutorial on Bayesian Optimization of Expensive Cost Functions, with Application to Active User Modeling and Hierarchical Reinforcement Learning", Brochu, Cora, and Freitas, 2010](https://arxiv.org/abs/1012.2599)
 - ["Bayesian optimization", Wikipedia](https://en.wikipedia.org/wiki/Bayesian_optimization)
 - [hyperopt Python package](https://github.com/hyperopt/hyperopt)