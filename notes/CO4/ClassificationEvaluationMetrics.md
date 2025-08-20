# Evaluation Metrics:

#### Evaluation Metrics explain the _performance_ of the model
They are quantitatice measures used to assess the performance and effectiveness of the machine learning model more specifically on _unseen data_

`.classification_report()` function displays the 
- precision
- recall
- f1-score 
- support


## Classificaiton Accuracy:

```
Accuracy = no of Correct Predictions / All Predictions
```
More suitable when there are 
- roughly equal number of samples in each class 
- all predictions and prediction errors are equally important

(this is rarely the case in rteality)

## Confusion Matrix:

dimension = (n x n) <br>
where n is no of categories

- Columns = Actual Labels
- Rows = Predicted Labels

Take a cat vs dog problem:


|   |Cat|Dog|
|---|---|---|
|Cat|Model predicts **cat** <br> Actual label is **cat** | Model predicts _cat_ <br> Actual label is ___dog___|
|Dog|Model predicts _dog_ <br> Actual label is ___cat___ | Model predicts **dog** <br> Actual label is **dog**|

> For **Binary Classification:**<br>
> - For the **dog** category: 

> |  |Dog|Cat|
> |--|---|---|
> |Dog| True Positive | False Positive |
> |Cat| False Negative | True Negative |

> - For the **cat** category: 

> |  |Dog|Cat|
> |--|---|---|
> |Dog| True Negative | False Negative |
> |Cat| False Positive | True Positive |

<hr>
<hr>

> For **Triary Classification:**<br>
> - For the **dog** category: 

> |  |Dog|Cat|Buffallo|
> |--|---|---|---|
> |Dog| ***True Positive*** | _`False Positive`_ | _`False Positive`_ |
> |Cat| `False Negative` | True Negative | True Negative |
> |Buffallo| `False Negative` | True Negative | True Negative |

> - For the **cat** category: 

> |  |Dog|Cat|Buffallo|
> |--|---|---|---|
> |Dog| True Negative | `False Negative` | True Negative |
> |Cat| _`False Positive`_ | ***True Positive*** | _`False Positive`_ |
> |Buffallo| True Negative | `False Negative` | True Negative |

Lesser the effectt of outliers, the lesser the confusion of the model in determining the actual k-neasest neighbours

## Precision:

Ratio of true positive predictions to the total number of actual instances in that category of the dataset

- It measures the ability of the model to capture all relavant instances

For a given category: 

Precision = $\frac{no(True Positive)}{no(True Positive) + no(False Positives)}$  
OR  
Precision = $\frac{no(True Positive)}{no(Predicted category values)}$

## Recall:

Ratio of true positive predictions to the total number of predictions in that category of the dataset

- It measures the ability of the model to capture all relavant instances

For a given category:

Recall = $\frac{no(True Positive)}{no(True Positive) + no(False Negatives)}$  
OR  
Recall = $\frac{no(True Positive)}{no(Actual category values)}$

## F1-Score:

Harmonic mean of precision and recall.

- Provides a balence b/w precision and recall
- Very useful when dataset is HIGHLY IMBALENCED

For a given category:
    
F1-score = $\frac{2(Precision × Recall)}{(Precision + Recall)}$

## Accurcay:

For the entire dataset:

Accuracy = $\frac{no(True Negatives) + no(True Positives)} {no(True Negatives) + no(True Positives) + no(False Negatives) + no(False Positives)}$  
OR  
Accuracy = $\frac{Total No Of True Predictions}{Total No Of Predictions}$

## Model Confidence Score:

It signifies how confident the model is in classifying a particular object to a certain category

> For example, given an image of a car, the model could have a confidence score of:
> - Car : 0.8
> - Truck : 0.15
> - Motorcycle : 0.05

## ROC (Receiver Operating Characteristic Curve):
- It's a Graph - `False Positive Rate` v/s `True Positive Rate`
- Gives us an idea of how accurately the model can distinguish between different classes

$True\ Positive\ Rate\ (TPR)$ = $\frac{no(True Positives)}{no(True Positives) + no(False Negatives)}$

$False\ Positive\ Rate\ (TPR)$ = $\frac{no(False Positives)}{no(False Positives) + no(True Negatives)}$

## AUC (Area Under Curve):
- It's the area under the ROC curve 
- Integrate the area under the curve

|AUC value| Model|
|--       |--    |
|high | very good model |
|0.5  | random model |
|low  | very bad model |

## Cross Validation

Testing will be done with different set of samples to get a good metric on the actual model performance  

**Generalization**: Model's ability to perform well on the unseen data

Given a training dataset, it's divided in to k number of folds where each fold is of the same size

> For example, let's take a dataset of size $100,000$  
> If the number of folds is 20, each fold must have $\frac{100,000}{20} = 5000$ samples 

### Leave one out

Here, we will discard one of the folds and proceed with the training.  
The discarded fold will be used for sub-testing.

_Advantages_:
- Less computationally expensive

_Disadvantages_:

- This will cause problems if the dataset is distributed in such a way that the discarded fold might have a highly biased set of samples

- We might have very less number of samples for testing too

### K-fold

For a given instance, leave-one-out cross validation is performed for a given dataset.  
This process (each instance) is repeated k times

The models trained in each iteration will be evaluated (accuracy will be determined) and the overall average of all the accuracies will be taken  
The model which has accuracy closest to the 

_Advantages_:
- Very-lucky or very-unlucky cases are mostly taken care of

_Disadvantages_:

- This will cause problems if the dataset is distributed in such a way that the discarded fold might have a highly biased set of samples (for that iteration)


### Stratified K-fold

It's basically given k-fold cross validation BUT in each iteration, the splitting is made sure in such a way that each fold has equal weightage of samples of every classes  

_Advantages_:
- Very-lucky or very-unlucky cases are mostly taken care of
- Model evaluation gives a more real-world result compared to above both 

_Disadvantages_:

- Dataset has to be very balenced
- Highly computatinoally expensive

> **Note**: For larger datasets, smaller values of k is preffered cause accuracy/score of each iteration drastically ↓ses / ↑ses rather than remaining consistent