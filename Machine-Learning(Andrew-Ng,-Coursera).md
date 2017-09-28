## Week 1

### Introduction

- Machine Leanring: A computer program is said to learn from experience E with respect to some class of tasks T and performance measure P, if its performance at tasks in T, as measured by P, improves with experience E.
- Supervisd Learning
- Unsupervised Learning

### Model Representation

- x^(i): input(superscript '(i)' is index, not exponentiation)
- y^(i): output
- X: space of input value
- Y: space of output value
- h(x): function 'h : X -> Y'
- training example: a pair of input and output
- training set: a list of m training examples
- regression problem: When Y is continuous
- classification problem: When Y is discrete

### Cost Function

- cost function: the accuracy of hypothesis function
- Squared error function
  - mean squared error
  - halve for convenience on the derivative term
  - this works well on almost of regression problem
- When we change one parameter of cost function, cost function draw an inverted parabola
- When we change two parameter of cost function, cost function draw paraboloid of revolution

### Gradient Descent

Gradient Descent Pesudo Code

    while not convergence:
        for all parameters:
            next parameter = current parameter - learning late * derivative of cost function by parameter

In Linear Regression, you can get `(h(x) - y) * x` as derivative of cost function by parameter
A derivative is different in on cost function