# Fundamentals of Neural Netwoeks

### Linear Regression (recap):

- $h_\theta (x_i) = \theta_0 + \theta_1x_i$

- minimize $J(\theta) = \frac{1}{2} \sum_{i = 1}^n {(y_i - h_0(x_i))^2}$

- $\frac{dJ}{d\theta_0} = - \sum_{i=1}^n {(y_i - h_0(x_i))}$ 


### Logistic regression

- $h(x) = \sigma (\sum_{i=1}^d \theta_ix_i)$

- $\sigma (x) = \frac{1}{1 + e^{-x}}$

- minimize $J(\theta) = \frac{1}{2} \sum_{i = 1}^d {(y_i - \sigma h_0(x_i))^2}$

# Perceptrons

> **Note:** If data is linearly separable in feature space, then perceptron is recommended, otherwise it is not recommended to use perceptron. Higher complexity models are prefered.

Most basic version has only one neuron

### Architecture:
![alt text](PerceptronArgitecture.png)


- **Step activation function:** takes an x value as input and then outputs a value b/w 0 and 1
    - $f(x) = W^T + b$  
    Activation function:  
    $g(f(x)) = \{1 ; f(x) > threshold\}$ $\{0 ; f(x) < threshold\}$
- **Error backpropagation function** Update weights in a perceptron

### Perceptron Algorithm:

1. Initialize weights (incl bias) random;ly also initialize learning rate.
2. Calculate the output of the network (forward propagation)
3. Update the weights (and bias) using gradient descent algorithm (backward propagation)
4. Iterate the process until convergence (change in weights/loss function is minimal OR MAX_ITERATIONS reached)

### Types of Perceptron:

- Single Layer perceptron:
    - Only learn linearly separable data
    - Doesn't have hidden layer
    - Input layer directly connected to output layer
 
- Multi Layer perceptron:
    - Can be used for more complex patterns
    - Has hidden layer
    - Hidden layer directly connected to output layer

### Terminologies:

- **Neuron/perceptron:** Interconnected processing units in each network
    - Each pperceptron consists of a 
        - weighted summation function
        - activation function

- **Layers:** Stacks of the neurons, forming pathways for informational flow
- **Input Layer:**  Receives raw data 
- **Output Layer:** Model output is taken from this layer
- **Hidden Layer:** 
- **Dense connectivity:** Each neuron in $i^{th}$ layer is connected to every perceptron in the $(i+1)^{th}$ layer

- **Activation function:** takes a value (weighted summation) as input and gives an output within a given range.
If value is greater than the threshold, the neuron is fired, else it is not.

- **Weights:** The strength of each connection between 2 neurons 
    - Take the number of neurons in $i^{th}$ layer to be $m$ and the $(i+1)^{th}$ layer to be $n$
        - One bias for each perceptron
        - no of parameters/weights = $mn + n$
        - no of biases = $n$

- **Loss function:** Function to change the weights

- **Optimizer:** Helps the network find the ideal combination of weights that minimizes the loss. 

- **Overgfitting:** When the network gets too good at "memorizing" the training data, it becomes bad at handling 

- **Iteration**: One forward and backward propagation

- **Epoch**: One/multiple iterations - i.e. - one complete pass throgh the entire dataset
 
### Example Training:

Training (Learning the weights)  
Consists of 
- Forward Propagation
- Backward Propagation

Assume there are 3 variables - $x, y\: and \: z$

Initialize the weights

Find $f = (x + y) * z$

$f = qz$  
$q = (x + y)$

![alt text](image.png)

> **Hyperparameter Alert**:   
>    - No of hidden layers in a network  
>    - No of neurons per layers in a network

#### Note: To avoid gradient explosion, we apply normalization