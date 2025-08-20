# Dimentinoality Reduction:

Why?

- if dimrnsions are high, there will be more irrelevant ffeatures and it will take more compute power

## Clustering:
Task of groupling a set of objectts in such a way that objects in the same group (cluster) are more similar to each other compared to other in different grps

Useful for:
- Organizing the data
- Understanding re hidden structure in data
- Preprocessing for further analysis

> Example:  
> - In a bank - finding the group of customers who can be eligible to take up a loan - low expenditure, high income
> - Recognize communitiess 

- Model based clustering algorithm
- Hierarchical based clustering algorithm

### Partition Based Clustering Algorithm (K-Means):

- We are given a dataset $D$ with $n$ samples  
$ D = \{X_1, X_2, X_3, ..., X_n\}$ 

- We have to categorize the data into $k$ clusters  
$S$ represents the collection of all clusters  
$S = \{C_1, C_2, C_3, ..., C_k\}$

- Each cluster $C_i$ is represented by the cluster center $\mu_i$

**"Within cluster sum of squared error/deviation"** is given by: 

$\sum_{i=1}^{k} {\sum_{x \in C_i} {|X_i - \mu_i|}^2}$

- We'll have to minimize this to make sure samples of similar features lie in the same cluster

#### Steps:
- k value is given in adavnce
- Randomly choose k data points (seeds) to be cluster centers
- Assign each cluster data point to a cluster centre - using a distance metric
- Re-compute the cluster centers using the curent cluster members
- If a convergence criterion is not met, go back to step 3 and repeat 
 
> **Hyperparameter alert:** distance metric used to and k value 
- Choosing the right seeds - Leader Algortihm

cosine distance:

$similarity(X_i, X_j) = $ 

#### Convergence:
- No re-assignment of datapoints to different clusters
- No change of  culuster centroid
- Min decrease off sum of square deviation

#### Time Complexity:

$O(t\:n\:d\:k)$  
where
- $t$ is the number of epochs
- $n$ is the number of samples
- $d$ is the dimension of each sample
- $k$ is the number of clusters


#### Find Optimal `k` value for k-means (Elbow Method):

- Higher value of k may lead to overfitting
- Method:
    - Find the SSE value for every value of k
    - Plot it across a graph
    - Find the point of significant change in slope
    - That point represents the optimal k-value

## Principal Component Analysis:

Unsupervised learning technique for extracting hidden (potentially lower dimentional) structure from higher dimensional datasets without losing much information

Uses:
- Visualization:
    - 2 dimensional data - can be visualzied
    - 3 dimensional data - can be visualzied
    - 4 dimensional data - can't be visualzied  
    Thus we try to reduce the dimensinos to help vizualize data
- Compression
- Noise Reduction

Finds the alternate representstion of the data of dimension $(d)$ in a smaller dimentional space $(d')$ without losing much information 

### Method:

- Find the directions where the data has maximum variance
- Minimize som of suared distannces between the points and their projections
- Principal components are eigen vectors of dataset's covariance matrix

### Algorithm:

- Normalize/Standardize the data
- Compute the covariance matrix
- Calculate the eigen vectors and eigen values
- Sort he eigen values in descending order and compute the principal components
- Reduce the dimensions of the dataset

$MinMax_i = \frac{x_i - x_{min}}{x_{max} - x_{min}}$

$cov(x_1, x_2) = \sum_{i = 1}^n \frac{({x_1 - \mu_{x_1})}({x_2 - \mu_{x_2}})}{n}$

$cov\_matrix: $

Eigen values are those $\lambda$ for which $|C - \lambda I| = 0$