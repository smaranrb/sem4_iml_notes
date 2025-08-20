# Decision Tree 

## Intro
- Can solve both _classification_ and _regression_ problems 
- Non Parametric model - but has "training"

### Examples

<img src = "DecisionTreeExample1.png" width = 49% height = 100%> <img src = "DecisionTreeExample2.png" width = 50%>

### Structure:
<img src = "DecisionTreeStructure.png" width = 80% height = 100%> 

## How to Choose the Root node (Measures of impurity)

In choosing the feature to be the root node, one must first evaluate the number of outputs of each category 

### Entropy

- Entropy of the dataset measures the uncertainity/randomness of the dataset
- _Complexity of dataset_ $α$ _Entropy_
- if binary_classification:
    entropy $\in_{} (0,1)$
- if n-ary_classification:
    entropy $\in_{}(0,log_2(n))$

$Entropy(S) = - \sum_{i=1}^c p_i \; log_{\:2}(p_i)$  
- where 
    - S is a node in the decision tree  
    - P probability that a sample belongs to $i^{th}$ category 

- Impurity of the note is measured by entropy
    - When entropy is low, the node is said to be pure

- Pure nodes = Pure Split
- Impute nodes = Impure Split

- Pure sub-split: All samples in each split belongs to a single category

### Information gain
> **Note**: The properties which describe each label

- if dataset has n features, we need to find the best fitting attribute for the root node 
- Measures the reduction in entropy value 

$Gain(S,A) = Entropy(S)- \sum_{v \;\in\; {values(A)}} {\frac{|S_v|}{|S|} Entropy(S_v)}$

$|S_v|$ is the cardinatity of the subsplit with condition v
$|S|$ is the cardinatity of the entire dataset

Prefered for datasets with less no of features since more no of computations are required

### Gini Index

Gini index measures how pure the decision nodes are

$Gini = 1 - \sum_{i = 1}^n (P_i^2)$

- A feature with lower index is considered for splitting.
- Lower Gini index means Higher Purity
- Higher Gini index means Lower Purity


Prefered for datasets with more no of features since lesser no of computations are required

> **Hyperparameter alert**: The measure of impurity (Gini Index/Information Gain) chosen is a hyperparameter

| Advantages | Disadvantages
| -- | -- |
| Easy to interpret (We get to know what happens in each node)| Tends to overfitting |
| No need for normalization or scaling | Small changes in the data alters the tree structure causing instability (unstable ML model)|
| Can be used for both classification and regression | Training time is relatively high |
| Not sensitive to outliers|

## When should one stop

When subset contains samples which all belong to a single category

# Ensemble Learning:

- Multiple models are given the same featues to predict and the class chosen by the majority of models is taken as the final prediction

- If the models chosen are all random decision trees, then we get a **Random Forest**

![alt text](RandomForestExample.png)

### Bagging : 

- Multiple models are learning independently (on random subset of samples) (here ,training of these models happens independently, prediction will also be independent)  

> Ex : Random forest

### Boosting : 

- Multuiple weak learners which learn one on top of each oteher (training happens sequentially)
- Each sequential model focuses on removing mistakes made by prev model by increasing the weight of misclassified samples
 