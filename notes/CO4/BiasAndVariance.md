# Bias and Variance

 Parts of error to focus on:
## Bias Error
- Reducable error
- The error introduced by approximating a real-world problem with a simplified model
- For example:
    - Take a linear regression model. 
    - If the dataset is alined more to a parabolic/non-linear, the model isn't exactly the best fit to the training set...
    - This is called BIAS error
- This arises from the simplicity of the model
- High bias error (+ low variance error) leads to _underfitting_  

$Bias$ = $Avg($ $\sum_{i = 1}^n Expected(X_i) - Actual(X_i))$

## Variance Error
- Reducable error
- Refers to the model's sensitivity to fluctuations in the training data
- This arises from the complexity of the model
- High variance bias (+ low bias error) leads to Overfitting  

$Variance$ = $Avg(($ $\sum_{i = 1}^n Expected(y_i) - Actual(y_i))²)$

## Outcome:
- We need to find a model which has a test-train error trade-off
- This is called $Bias$ - $Variance$ Trade-off

### Irreducable Error / Noise
- By default there will be parameters (however small they may be), which are uncontrollable. 

$MSE$ = $Bias^2$ + $Variance$ + $(Noise$ x $k)$
