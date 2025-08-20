# Hyperparameter Tuning

## Parameters v/s Hyperparameters:

### Parameters:
A parameters are internal values (values based on which the model is directly constructed) corresponding  which are adjusted during training
> Ex: 
> - $Θ$ is a parameter of the linear reg. model $(Θ_0 + Θ_1x_1 + Θ_2x_2 + ...)$  
> - Weights and biases of neural networks

### Hyperparameters:
Hyperparameters are external values which are used by the learning algorithm only when it's learning   
However, they are NOT a part not a part of the model itself, i.e. they're no longer used when 

> Ex:  
> - Linear Regression:
>   - $learning\:rate$ is a hyper-parameter, which in and itself is not used in the final model.
>   - Optimization algorithm for regression (gradient descent, stochastic gradient descent, batch gradient descent, etc.)
>   - Loss function
>   - Initial values of parameters  
> - KNN:
>   - $K$ value in KNN
>   - Feature Selection out of all features
>   - distance metric used
>   - value of p in minkovsky distance
> - Decision Tree:
>   - measure of impurity (Information Gain / Gini Index)
>   - Max no of nodes
>   - Max depth of tree
>   - No of decision trees in Random Forest
> - Ensemble Learning:
>   - Bagging/Boosting model
> - General:
>   - No of epochs
>   - train-test split
>   - No of layers in ANN/CNN 
> - Cross Validation:
>   - Value of $K$ in K-fold

Choosing optimal value of hyper-parameters is essential for finding the optimal values of parameter.

## Methods of Hyperparameter Tuning:

Process of selecting the best set of hyperparameters for an ML model

### Grid Search:

- **Search Space**: The space/range of values with which we are chooosing hyperparameters from is the search space.

- While training, the model is trained with different set of hyperparameters whose values are taken from the search space

    > It's a brute-force method for finding hyperparameters

### Random Search:

### Bayseian Optimization