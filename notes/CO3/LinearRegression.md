# Linear Regression

### Deterministic models
There is a pre-determined method to predict the output <br>
For example, V = I(R) [Ohm's law], Hooke's law

### statistical models

|Co relation|Regression| 
|--|--|
|||

## Loss Function

### Mean Square Loss Function:
The error between predicted output and expected output
"penalty for a bad output"

### Sum of Sqared errors:
    L = (i = 1 -> m) (yi - hΘ(xi))²

    L: Loss 
    y: expexcted outcome (from dataset)
    hΘ: predicted value (from learning model)
        hΘ = Θ0 + Θ1(x)
        Θ0: Bias (y-intercept)
        Θ1: Weight (slope of that line)

 ## Gradient Descent Algorithm:

 ### Terminologies

- **Cost function:** 
It measures the sqyared difference b/w predicted and actual values

- **Gradient:** 
The slope of the line 

- **Trainable parameters:** Θ0, Θ1, Θ2, ...

- **No of training samples:** m

- **Inputs/Features:** x

- **Target Label:** y

- **ith training sample:** (xi, yi)

> x_subscript_i - ith feature <br>
> x_subscript_i_superscript_k - ith feature kth sample

### Output of more than one feature:

    h(x) = Θ0 + Θ1 (x1) + Θ2 (x2)
    OR
    h(x) = Σ(Θi . xi)
           (i = 0->m)
        Note that Θ0 is always the bias (first term will be Θ0 x0 = Θ0)

How can we minimise the loss function?

- Objective: to minimize J where
        
        J = (1/2) Σ (yi - (Θ0 + Θ1 xi))² 
    differentiate J to find minima and there you have it! That's the slope which gives yohu the minimum value of J

To calculate new values of Θ0, Θ1, ...

    Θ0 new = Θ0 old - n (dK / dΘ0)
    Θ1 new = Θ1 old - n (dK / dΘ1)

If it's gradient ascent algo

    Θ0 new = Θ0 old + n (dJ / dΘ0)
    n: learning rate

It's continued till `dJ / dΘ0` reaches zero (0) 

## Learning algorithmns

### Batch Gradient Descent
- Single parameter update wrt all training samples

### Mini batch gradient descent
- Single parameter update wrt a batch (subset) of training sample
    > Hyperparameter alert: no of samples in each batch

### Stochastic Gradient descent
- Single parameter update happens wrt one taraining sample

#### Learning rate:
- At what rate shoulld you update Θ0 and Θ1 (agressive or soft)
- Learning rate scheduler: dynamically changes learning rate wrt no of epochs
- Initially learning rate is highrer... but it slowly reduces as model reaches "global optimal point"
- Setting learning rate high may lead to overshooting
- Setting learning rate low may lead to too much time training 