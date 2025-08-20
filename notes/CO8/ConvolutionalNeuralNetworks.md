# Convolutional Neural Network

## Intro

### Difference b/w Convolutional and Multi-layer Perceptron

Multi Layer perceptron expects features as input (feature extraction may be required)

> Ex: MNIST dataset $→$ 28x28x1 image is flattened to 784x1

### Problems with image flattening (stretching 100x100x3 to 30Kx1) :
- High diumentionality (many number of parameters)
    - > Ex: 30Kx1  dimension vector with a 30K → 4 → 4 → 1 network could have upto 120K parameters
- Neigbouring pixel relationship is lost

### CNNs / DCNs:

CNN takes care of feature extraction and classification

CNN Is a multi layer neural network with
- Local Connectivity 
- Weight Sharing

## 

CNN learn features in hierarchical 

Basic features outline, dots, arcs, boundaries are learnt in lower layers

Complex (problem specific) features like structure, circles, etc are learnt in top layers

### Connectivity:

|Global Connevtivity|Local Connectivity|
|--|--|
|![alt text](image.png)|![alt text](image-1.png)|
### Weight Sharing:

Weights of connections between different neurons are sjared with other connections which reduces the overall number of weights/parameters required

### Layers:

1. Input Layer (Image/Video)
2. Convolutional  layer
3. Non-linearity layer (Sigmoid, relu, etc.)
4. Pooling layer (max pooling, average pooling)
5. Fully Connected Layer
6. Classification Layer

### Convolution Layer

Take input data of 32 x 32 x 3 (3 for RGB)  

- We'll be passing a filter of fixed dimensions (say 5 x 3 x 3) and convolve it over the image
    - $value = \sum {W^TX + bias}$
    - Each time the filter is convolved, we get a value
> **Hyperparameter Alert:** Filter dimension filter is a hyperparameter

- Once one instance of the convolution is performed on the part of the image, the filter is shifted by a _horizontal stride value_ (typically 1 pixel).  
Once the row is convolved, the filter is shifter down by a _vertical stride value_  
> **Hyperparameter Alert:** Both Stride values are hyperparameters

- Each value after convolution will be a part of a corresponding position in the _output feature map_

- Sometimes, when input feature dimensinos has to be maintained, we cana pad $p$ border pixels of 0 to the left, right, top and bottom of the image. 

- There can be multiple convolutions with different weights and same dimensions to get multiple feature maps  
Each convolution layer consists of n output feature maps

- There can be n convolution layers

- As we go further in layers, spatial dimensions decreases but depth increases

### Pooling Layer

Reduces computational requirement - this is needed since conv layers increase the depth by a lot even though they reduce spatial dimension

> **Note:** Max pooling has no parameters

- Can identify sharp edges when convolution layer can't.  
- Also has stride and padding properties

#### Max Pooling:

- Returns max value of the image/feature map pixels falling under fiter dimension 

#### Average Pooling:

- Returns average value of the image/feature map pixels falling under fiter dimension 

### Droput Layer

- Performs regularization - to reduce chances of overfitting

- During model training, random connections are removed as and when new layers are added

**Drouput factor / Drouput rate** = %tage of connections between the layers that have to be removed

> **Hyperparameter Alert:** dropout factor is a hyperparameter 

- can lead to underfitting when drouput factor is very less

### Non-linearity Layer

Activation Functions:
- Sigmoid
    - $\sigma(x) = \frac{1}{1 + e^{-x}}$
- ReLU
    - $max(0, x)$
- Leaky ReLU
    - $max(0.1x, x)$
- tanh
    - $tanh(x)$
- Maxout
    - $max(w_1^Tx + b_1, w_2^Tx + b_2)$
- ELU

### Fully Connected Layer

- Dense layer (wrt to the prev set of neurons)

- No of layers = no of output classes

### Loss functions:

#### Softmax activation function:

- Say the FC layer will generate values for each class to be $z_1, z_2, z_3$ and $z_4$ (these are the model outputs)

- This function normalizes the data such that it generates the probablility output for each class


#### Cross Entropy Loss Function:

- Finds the cross entropy betweeen true labels and model predictions

- $cross \; entropy (y, s) = - \sum_{i=1}^c {y_i . log(s_i)}$

where 
- $y_i$ =  actual label (one hart encoded) of the $i^{th}$ sample
    - for example, [1 0 0] is  the label for class 0
- $s_i$ = predicted probability (softmax) for all classes 
    - for example [0.8 0.15 0.05]

### Batch norm mlayer

Also trainable layer

## Standard CNN Models

### LeNet-5:

Input dimensions: 32 x 32 x 1

#LayersL = 2 concoluion layers + 3 fully connected

- L1: Convolution -> 28x28 - 6
- L2: SubSampling -> 14x14 - 6
- L3: Convolution -> 10x10 - 16
- L4: Subsampling -> 5x5 - 16
<hr>

- L5: Fully Connected layer - 25 x 1 

Subsampling = max pooling
Subsampleing filer size : 

### AlexNet:

Input dimensions: 227 x 227 x 3
11 x 11
55 x 55 x 96

8 trainable layer - 5 conv layer and 3 FC layers

70M parameters

Relu training = 1.5 x Sigmoid training (cause sigmoid is more computationally expensive)

![alt text](image-3.png)

### VGG-16:

All layers = 3x3

no of filters is varied per layer

![alt text](image-2.png)


# CO 9

**Depth of layer** = no of trainable layers

Top 5 error rate: 
 - Take the samples 
 - take the top 5 most confident samples
 - avg of their errors

Obstacles for more no of layers:

- Overfitting
- Vanishing gradient / explosion gradient 
    - can be somewhat addressed by batch normalization

Degradation problem (Extension of vanishing gradient problem)

Addressed in resnet by "residual connection"

