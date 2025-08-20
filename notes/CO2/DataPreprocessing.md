# Preprocessing Data

## Terminology

### Feature
Each variable of every object is called a feature. For example, the height and weight arefeatures of a human <br>
Representing the features in the form of a column vector is a _feature vector_ (X [of dimensions (d x 1)] )

- Let's take a greyscale image of dimensions (28 x 28 x 1)
- To represent it in the form of a feature vector

![Alt text](DataPreparation1.png)


MNIST Dataset - Image dataset having handwritten digits. Total 60K samples

### Training Set
    Samples used to train the model

### Validation Set
    Samples used to tune the hyper-parameters involved in the model training

### Test Set
    Samples used to test the accuracy/performance of the model on unseen data 


### Feature Engineering
    Preprocessing the raw data before feeding into an ML model  
2 stages
- Feature Transformation: converting the real world features into a form that the ML model can interpret
- Feature Selection: not all features are useful for the model. selection of important features to the model 

### Generalization

### Parameters
- Weights of a neural network edge 
- Bias

## Data and it's Types

### Categorical/Qualitative data
- _Normal data_ - dosen't maintain an order (ex: Sex - all sexes have equal importance) 
- _Ordinal data_ - maintains an order (ex: Army Ranking - there are higher order/lower order )

### Numberical/Qualititive data
- _Discrete data_ - infinite possible values within a given range 
- _Continuos data_ - finite buckets of numerical values 

## Handling Missing Data

### Delete missing values

- _When can we delete?_
    - When you have a lot of data left over
    - When the model can be trained with few-shot learning

- Methods
    - Delete the entire row
    - Drop entire column

### Replace missing values
- Replacing with  arbitrary (random value)
- Replace with central tendency measure of that column (mean/median/mode)

## Scaling and Normalization

### Scaling

- _Why scale data?_
    - ensure all features contribute equally to aviod  domination of features with larger values
    - reduce impact of outliers
    - faster model covergence 

- Methods:
    - normalization
    - standardiatiuon

### Normalization

- Min Max Normalization
    - Method where every value is scaled to exist within a range from 0 to 1 <br>
    Ex: 132.32 → 0.13232

            x(Normalized) = (x - x_min) / (x_max - x_min)

### Standardization

- Method where each feature in the data is made to have zero mean and unit variance. 
- Basically z-score normalization

        z = (x - μ) / σ

        σ = √((x - μ)² / N)

|Normalization|Standardization|
|--|--|
|Rescales values to b/w 0 and 1 | Centers data around zero mean and scales to a standard deviation of 1|
|Sensitive to outliers | Less sensitive to outliers|
|Retains shape of original distribution | Changes shape of original distribution|
|Used when data is distributed in similar range | Used when data contains outliers|

## Dealing with Outliers

**Outlier:** a value that is present otuside the preceived domain of the function

### Detect outliers:

- Box Plot
    - Bounds
        - Upper Bound: μ + 3σ
        - Lower Bound: μ - 3σ
    - Percentile values:
        - 25%tile - 1st quartile
        - 50%tile - median
        - 75%tile - 3rd quartile
    
    > Hyperparameter Alert

- Z-Scores
    
        z = (x - μ) / σ
    - Assuming data follows normal distribution
    - Accepted z-score vals: z = μ ± 3σ

### Handle Outliers

- Capping and Flooring:
    - Capping: Replace all values above upper bound to upper bound value
    - Flooring: Replace all values above lower bound to lower bound value

- Inter Quartile method:
    - Replace all outliers with IQR value
    - Q1 = 25%tile value
    - Q3 = 75%tile value
    - IQR: Interquartile method
    - Upper Bound / Lower Bound ± 1.5 IQR
    > Hyperparameter Alert

## Encoding Categorical Variables

### Label Encoding
- Each categorical value is converted to an integer value
- Maintains the same dimensions of vector
> Ex: <br> 
> [small, medium, high] = [1, 2, 0] (based on alphabetical order) <br>
> [small, medium, high] = [2, 1, 0] (based on descending value) 

### One Hart Encoding
- Each label is categorized into 0 or 1
> Ex: Take a label "animal" to be separated as <br>
> |Cat|Dog|Fish| ... for|
> |--|--|--| --|
> |0|1|0| dog sample|
> |1|0|0| cat sample|
> |0|0|1| fish sample|
