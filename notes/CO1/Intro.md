# Artificial Intelligence

### Definitions:
- exhibiting behaviours that would be regarded intelligent if they were exhibited by human beings

- study of techniques for solving exponentially hard problems in polynomial time by exploiting knowledge about the problem domain

### The Turing Test
- A human judge asks a question to an unknown recepient - which could be another human or machine.
- If the human judge can not discern between a human response and machine response, that machine is said to have passed the Turing Test 

### The Chinese Room Arguement
- A person who doesn't know chinese is locked in a room with the entire chinese literature at their disposal.
- How many questions should he answer in order to say he's a chinese expert

## Machine Learning

#### The branch of AI that allows computers to learn from data and past experiences to make predictions.

### Terminologies:

- **Dataset**: A set of sample data using which an ML model is trained 
- **Featuers**: Independent variables based on which output is predicted (used as input to a model)
- **Lables**: Dependent variables - which is the expected output (output of the model)
```
    z = f(x, y)
where
    z:    dependent variable    - label
    x, y: independent variables - features
``` 

### Types of learning algorithms:

- **Deductive learning:** <br>
Rules of the problem are hard coded (ex: to multiply 2 numbers)

- **Inductive learning:** <br>
No rules given ahead, mapping of input to output is supposed to be generated (ex: supervised learning)

- **Few-shot learning** <br>
When a model is trained with a small size of data

### Types of ML Algorithms:

- Unsupervised learning:
    - Clustering (grouping)
    - Dimentionality reduction (compressino)

- Supervised learning:
    - Classification
    - Regression

- Reinforced learning (learning though reward and penalty)
    > here, the model is called _agent_

- Semi-Supervised learning:


### Regression:

- A supervised learning algorithm
- Objective - to predict a continuos (no distinct segments, i.e. infinite segments) value

```
    f = w0 + w1(x)
where
    f is the dependent variable (output)
    x is the independent variable (input)
    w0 is the y-axis intercept
    w1 is the coeffecient

    (Resembles y = c + m(x))
```

### Classification

- A supervised learning algorithm
- Objective - to predict a discrete (distinct segments) value
```
    y = w0 + w1(x)

    x = 1/(1 + e^(-y))
```

### Clustering

- An unsupervised learning algorithm
- Objective - to group data into clusters having a common characteristic/pattern

### Association Rule Learning

- An unsupervised learning algorithm
- Objective - to recommend something to a client based on client demographic

## Applicaitons of ML

### NLP 

- Objective - to understand how computers and humans communicate using linguistics and ML
- Mainly deals with text data
- Ex: Sentiment analysis from text, Text Summarization, Programming language translation

### CV (Computer Vision)

- Objective - to train model to understand and interpret visual data
- Mainly deals with image/visual data
- Ex: Facial Recognition, Self-driving cars, Robotic automation, Medical imaging
