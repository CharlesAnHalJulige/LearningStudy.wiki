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

## Week 2

### Multivariate Linear Regression

#### Notation

- n: number of features
- `x^(i)`: input (features) of `i`-th training example, generally `n+1`-dimensional vector
- `x_j^(i)`: value of feature j in i-th training example
- `{theta}`: `n+1`-dimensional vector of parameters
- hypothesis function: `h_{theta}(x) = {theta}^{transpose} * x^(i)`
- For convenience, `x_0 = 0`.

#### Skill for Gradient Descent

##### Feature Scaling

Make sure features are on a similar scale. Generally `-1 <= x_i <= 1` or `-0.5 <= x_i <= 5.0`.  
This can be achieved with **feature scaling** and **mean normalization**.

- `x_i`: `i`-th feature
- `u_i`: average value of `x_i` in training set
- `s_i`: the range of values(`max(x_i) - min(x_i)`) or standard deviation.

##### Choose proper Leaning Rate

- There is **Automatic convergence test**, but not recommended
- Too large learning rate: const function value may not decrease on every iteration; may not converge
- Too small learning rate: slow convergence

##### Choose proper feature

It's better use only `area` than both `frontage` and `depth`(`area = frontage * depth`)

##### Polynomial Regression

You can use `x1 = (size)`, `x2 = (size)^2` and `x3 = (size^3)`  
You can use even `x4 = {sqrt}(size)`
The important thing to keep in mind is feature scaling

### Computing Parameters Analytically

Calculate optimal `{theta}` by using differentiation.

- Design Matrix: `X = [ x^(1) x^(2) ... x(m) ]^(transpose)`
- `{theta} = (X^(transpose) * X)^(inverse) * X^(transpose)y`
- Matrix computation is exponentially slower(`O(n^3)`) as n is larger(currently n = 10000 is boundary point)