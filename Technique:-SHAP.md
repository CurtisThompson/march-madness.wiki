SHAP is a Python package that can be used to explain how black-box machine learning models reach their predictions. It is usable with most model packages.

# Why Is Model Interpretability Important?

As AI and machine learning becomes more prominent in the public eye, there will be an increase in questions about the ethics of using machines to make decisions. Without understanding how our machine learning models make their decisions we cannot be sure they are working without bias or discrimination. Furthermore, understanding how models reach certain decisions can help domain experts to suggest improvements to the models.

This is now being prioritised by major tech organisations. Transparency is a key principle in [Microsoft's Responsible AI Standard](https://blogs.microsoft.com/wp-content/uploads/prod/sites/5/2022/06/Microsoft-Responsible-AI-Standard-v2-General-Requirements-3.pdf). The first goal of transparency is for system users to be able to understand how AI reaches its conclusions.

As such, there are a range of interpretability tools available such as [InterpretML](https://interpret.ml/) and [SHAP](https://github.com/slundberg/shap).

# SHAP

As explained on the SHAP GitHub page: _"SHAP (SHapley Additive exPlanations) is a game theoretic approach to explain the output of any machine learning model. It connects optimal credit allocation with local explanations using the classic Shapley values from game theory and their related extensions"_.

SHAP values are additive values for a prediction that explain how each feature is combined to create the final prediction, there is one SHAP value per feature. Once you have your SHAP values you can create several different plots to understand them and the model:
 - bar
 - beeswarm
 - decision
 - force
 - heatmap
 - image
 - partialdependence
 - scatter
 - text
 - waterfall

One of the most utilised and easy to understand plots is the force plot, it visualises how each individual feature was combined to reach the final value.

![shap_force_example](https://user-images.githubusercontent.com/16989865/223982736-d9b20a37-f954-4443-be7c-a5e43b35fa57.png)

As you can see from the above plot, LSTAT was the most important feature to increasing the final prediction to 24.41. On the other hand, RM was the most important feature in decreasing the final prediction. The actual value of each feature (as passed into the model) is also given on the plot.

# Further Reading
 - [SHAP GitHub Repository, Scott Lundberg](https://github.com/slundberg/shap)
 - [Interpretable Machine Learning with XGBoost, Scott Lundberg](https://towardsdatascience.com/interpretable-machine-learning-with-xgboost-9ec80d148d27)
 - [Microsoft Responsible AI Standard](https://blogs.microsoft.com/wp-content/uploads/prod/sites/5/2022/06/Microsoft-Responsible-AI-Standard-v2-General-Requirements-3.pdf)
