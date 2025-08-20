# Classification

### Regression v/s classification:
||Classification|Regression|
|--|--|--|
|Target data | Categorical/Discrete | Continuos |
|Graph |<img src = "ClassificationGraph1.png" width = 330 height = 247>|<img src = "RegressionGraph1.png" width = 330 height = 247> |
|Function name|Discriminant Function|Regressor Function|
|Function power|Linear/Non-linear|Linear|
|Examples| Will it be hot/cold tomorrow|What's the temperature tomorrow|

### Types:
- Binary Classifier
- Multi-class Classifier
- Multi-label Classifier

### Challenges:
- Imbalenced dataset:
    - Majority class features are more exposed than minority featrues
        > Ex: If road classifier model is exposed to more clear-road condition more than wet-road or inclement-road condition, the model will be biased to the clear-road condition 

- Intra-class variability:
    - Within same class, higly varying data is present
        > Ex: Same person's pictures are taken from various angles, but features in the pictures can be different 

- Inter-class similarity:
    - Multiple classes have vary similar features 
        > Ex: Twins data - their facial/body features may be very similar  but each individual belongs to separate categories 

> What kinda loss function would be required for a multi level classification problem?

## K-Nearest Neighbour

- No training required => No parameters to update (like Θ0, Θ1, ...)
- To make a new prediction, the algorithm finds the closest data points (nearest neighbours) in the training dataset 
- Disadvantages:
    - Too much time to predict (cause it needs to compute distance to k neighbours for n features)
    - Overreliance on the accuracy of the input dataset 

> **Hyperparameter alert:** The value of k (1,2,3,...) is a hyperpatameter <br>
> Higher the k-value, lesser is the effect of outliers

### How to predict:

1. Load pre-processed data
2. Split into training and testing dataset
3. Choose the value of k
4. Select a distance metric and calculate the distance
5. Identify the first k-neasest neighbours
6. Count the no of neighbours in each category
7. Identify the majority category
8. Classify the point according to the majority category

> **Hyperparameter alert:** The distance metric is a hyperpatameter <br>

### Types of Distance metrics: 
- Euclidian distance (L2)
        
        d = √(x2 - y2)² + (x1 - y1)²
    
    - effect of outlier is more apparent here...
    - preffered for cleaner data

- Manhattan distance (L1)

             (d) 
        d =   Σ   | yi - xi |   
            (i=1)

    - effect of outlier is less here...
    - preffered for datasets with more outliers
            
- Minkowski distance

            | (d)               |^(1/n)
        d = |  Σ   | yi - xi |ⁿ |  
            |(i=1)              |

    - If n = 1: d = Manhattan distance
    - If n = 2: d = Euclidian distance

    > **Hypeerparameter Alert:** Value of n is a hyperparameter

### Choice of k-value

- If the no of categories is even - choose an odd number 
- If the no of categories is odd - choose an even number
    - if ties arise even after this, dynamically increment k by 1

### Data Preperation

- Rescale data
    - Have a common scale for optimal performance
    - Min Max Scaling / normalization (wo/ outliers)
    - Standardization (w/ outliers)

- Addressing of missing vales
    - First k-nearest neihgbours may vary based on prersence/absence of missing data

- Lower Dimentionsality
    - benefits for feature selection to reduce the input feature space which makes it more suitable for lower dimentional data
    -  mainly less features = less computation requited 

```        
Time complexity = O(nd)         
    where :
    n = no of. samples
    d = dimension of input data (no of features)
```

> **Curse of dimensionality**: As no of dimensions increases the volume of the input space increases at an exponential rate

> **Linearly Separable Data:** If a linear function can be used to distinguish between categories, it's linearly separable data <br>
> <img src = "ClassificationGraph1.png" width = 310 height = 247>

### Other names for KNNs:
- Instance based learning: 
    - model prediction takes place when new point is taken into consideration
- Lazy learning
- Non parametric

### Visualization:

- Prediction regions are created on graph

### Confusion matrix:

if no of classes are n:
- dimension of confusion matrix = (n x n) 

Support: how many samples belong to a particular class from test set

|  |Dog|Cat|
|--|---|---|
|Dog| Prediction - dog <br> Actual - dog| Prediction - dog <br> Actual - cat|
|Cat| Prediction - cat <br> Actual - dog | Prediction - cat <br> Actual - cat |
