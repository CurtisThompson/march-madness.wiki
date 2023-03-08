The following page details some of the evaluation metrics and loss functions used in this project.

# Accuracy

Accuracy is one of the most simple metrics that can be used. In simple terms, what proportion of our predictions were correct:

$$
{Accuracy} = {{Number\ of\ Correct\ Predictions} \over {Total\ Number\ of\ Predictions}}
$$

It can also be expressed in terms of true positives, false positives, true negatives, and false negatives.

$$
{Accuracy} = {{TP + TN} \over {TP + FP + TN + FN}}
$$

Accuracy can range from 0 to 1. A higher accuracy is better.

# F1 Score

If we know our true positives and true negatives, we can also calculate our precision and recall. Precision is the proportion of retrieved items that are relevant. Recall is the proportion of relevant items that are retrieved.

$$
{Precision} = {{TP} \over {TP + FP}}
$$

$$
{Recall} = {{TP} \over {TP + FN}}
$$

The F1 score is the harmonic mean of these two metrics.

$$
{F_1\ Score} = {{2} \over {{Recall}^{-1} + {Precision}^{-1}}} = {{2TP} \over {2TP + FP + FN}}
$$

F1 score can range from 0 to 1. A higher score is better.

# Log Loss

Log loss is also known as logistic loss, and indicates how close predicted probabilities were to their actual values.

$$
{Log\ Loss} = {1 \over N}{\sum_{i=1}^N y_i*{log}(p(y_i)) + (1-y_i)*{log}(p(1-y_i))}
$$

Log loss can range from 0 to 1. A lower loss is better.

# Brier Score

Brier score is a loss function that is equivalent to applying the mean squared error to the loss.

$$
{Brier\ Score} = {1 \over N}{\sum_{i=1}^N (y_i - p(y_i))^2}
$$

Brier score can range from 0 to 1. A lower score is better.