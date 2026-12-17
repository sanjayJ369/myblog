---
title: "Neural Networks 101: Learning from Examples (Part 2)"
date: 2026-12-06
draft: false
build:
  list: never
math: true
mathStyle: sketch
aliases: ["/posts/neural-networks-part-2/"]
categories:
  - Machine Learning
tags: ["learn", "machine-learning", "neural-networks"]
---

In the [previous post](/posts/neural-networks-101-part-1/) we saw how the weights of a single neuron are modified based on a single student example. Now, with several students, we need to find the loss for the whole dataset.

### Loss for the Whole Dataset

For one student the loss is $(z - t)^2$. We need a similar single number that tells us how wrong we are across the whole dataset. Here the natural choice would be to take the average of the losses:

$$
\text{total loss} = \frac{L_A + L_B + L_C + \dots}{N}
$$

where $L_A$ is the loss of student A's prediction and $N$ is the total number of students.

$$
= \frac{1}{N} \left( (z_A - t_A)^2 + (z_B - t_B)^2 + \dots \right)
$$

where $z_A$ is A's prediction and $t_A$ is A's target. This is the **Mean Squared Error** (MSE).

One more thing: we use the average, not just a sum. A sum would be misleading, because our loss would grow if we use more data, even if each prediction is just as good.

#### Why loss and not error?

I think this is a good point to re-mention why we use the loss instead of the error to indicate how wrong we are. Here is a small example. Consider a neuron with weights $w_1 = 6$, $w_2 = 0$, $b = -2$ and the following students:

| Student | Hours studied ($x_1$) | Hours slept ($x_2$) | Marks scored ($t$) |
|---|---|---|---|
| A | 2 | 1 | 12 |
| B | 4 | 2 | 20 |

The prediction is $z = w_1 x_1 + w_2 x_2 + b$:

| Student | Prediction ($z$) | Error ($z - t$) | Loss ($L = E^2$) |
|---|---|---|---|
| A | $(6)(2) + (0)(1) - 2 = 10$ | $10 - 12 = -2$ | $(-2)^2 = 4$ |
| B | $(6)(4) + (0)(2) - 2 = 22$ | $22 - 20 = +2$ | $(2)^2 = 4$ |
| **Average** | | $0$ | $4$ |

Now say we want to calculate how wrong we are by taking an average. The average error is $0$, which kind of deceives us by making it look like there is no mistake. The average loss is $4$, which clearly indicates we are wrong.

### Averaging the Slopes

Now that we know how wrong we are, next we must find how to tune the weights: how do we change them, and by how much? This is given by the partial derivative, i.e. the slope.

We get the average of the slopes as well. What we are essentially doing here is checking how changing $w_1$ affects the loss for each student, then we take the average, just like we did for the loss. Then, with the values we got, we update the weights and bias.

Let's take students A and B ($x_1$ = hours studied, $x_2$ = hours slept) with $(w_1, w_2, b) = (3, 2, 1)$:

**Student A**, $x_1 = 2$, $x_2 = 1$:

$$
z_A = w_1 x_1 + w_2 x_2 + b = (3)(2) + (2)(1) + 1 = 6 + 2 + 1 = 9
$$

$$
\text{error} = \text{prediction} - \text{actual} = 9 - 12 = -3 \qquad \text{loss} = (-3)^2 = 9
$$

**Student B**, $x_1 = 4$, $x_2 = 2$:

$$
z_B = (3)(4) + (2)(2) + 1 = 12 + 4 + 1 = 17
$$

$$
\text{error} = 17 - 20 = -3 \qquad \text{loss} = (-3)^2 = 9
$$

The average loss:

$$
\frac{1}{2}(9 + 9) = \frac{18}{2} = 9
$$

Each student's slope comes from $L = (z - t)^2$, the same as in Part 1:

$$
\frac{\partial L}{\partial w_1} = 2(z - t)(x_1)
$$

$$
\frac{\partial L}{\partial w_1}\bigg|_A = 2(-3)(2) = -12 \qquad \frac{\partial L}{\partial w_1}\bigg|_B = 2(-3)(4) = -24
$$

The average slope:

$$
\frac{1}{2}(\text{A's slope} + \text{B's slope}) = \frac{1}{2}(-12 - 24) = \frac{-36}{2} = -18
$$

The average slope value $-18$ indicates that we need to increase weight $w_1$ to reduce the loss:

$$
w_1 \leftarrow w_1 - \eta \frac{\partial L}{\partial w_1} = 3 - (0.1)(-18) = 3 + 1.8 = 4.8
$$

If we do the same for the other values, we get the gradients $(-18, -9, -6)$, and the new weights are $(4.8, 2.9, 1.6)$.

**Note:** one thing that is a bit confusing: when the slope is positive, *decreasing* the weight reduces the loss. Let's take a moment to think about what the slope is. A quick reminder: the slope is between the loss and the weight. A slope of $6$ indicates that for a small increase in the weight, the loss increases 6 times as much. So with a positive slope we decrease the weight, and with a negative slope like $-18$ we increase it. The minus sign in $w \leftarrow w - \eta \frac{\partial L}{\partial w}$ takes care of both.

### More Students

In Part 1 we observed that in each step we were moving towards the plane. Now with 2 students, we have a line towards which our values move. What if we add a 3rd student? We might get a single point that the weights move towards. And if we add a 4th student, there is no perfect point for the values to move towards.

The path also stops being a straight line. Each student pulls along their own facts, and the step is the average of the pulls, so the direction is a blend that keeps changing as the errors shrink.

{{< students-3d >}}

### The Code

The same thing for all four students, in NumPy:

```python
import numpy as np

# each row is one student: hours studied (x1), hours slept (x2)
facts = np.array([[2.0, 1.0],   # A
                  [4.0, 2.0],   # B
                  [1.0, 3.0],   # C
                  [3.0, 2.0]])  # D
targets = np.array([12.0, 20.0, 13.0, 19.0])  # marks scored

weights = np.array([3.0, 2.0])
bias = 1.0
learning_rate = 0.05

for i in range(1001):
    # one prediction per student
    predictions = facts @ weights + bias

    # how far off each prediction is
    errors = predictions - targets

    # mean squared error over all the students
    loss = np.mean(errors ** 2)

    # average slopes over all the students
    dw = 2 * (errors @ facts) / len(targets)
    db = 2 * np.mean(errors)

    # update weights and bias
    weights = weights - learning_rate * dw
    bias = bias - learning_rate * db

    if i % 200 == 0:
        print(i, round(loss, 4), weights.round(4), round(bias, 4))
```

Output:

```text
0 13.0 [3.9 2.7] 1.35
200 0.7413 [3.3698 2.3848] 2.762
400 0.702 [3.2815 2.2209] 3.3369
600 0.6957 [3.246  2.1552] 3.5676
800 0.6946 [3.2318 2.1288] 3.6602
1000 0.6945 [3.226  2.1182] 3.6973
```

Being honest, I think the code is a bit tricky to read, so here's a quick breakdown of the statements.

#### Predictions

`facts` is a $4 \times 2$ matrix: the first column is hours studied ($x_1$) and the second is hours slept ($x_2$). `weights` is `[3, 2]`, i.e. $w_1$ and $w_2$. It's a 1D array, not a matrix.

```python
predictions = facts @ weights + bias
```

$$
\begin{bmatrix} 2 & 1 \\\\ 4 & 2 \\\\ 1 & 3 \\\\ 3 & 2 \end{bmatrix} \times \begin{bmatrix} 3 \\\\ 2 \end{bmatrix} + 1.0 = \begin{bmatrix} 2(3) + 1(2) \\\\ 4(3) + 2(2) \\\\ 1(3) + 3(2) \\\\ 3(3) + 2(2) \end{bmatrix} + 1.0 = \begin{bmatrix} 9 \\\\ 17 \\\\ 10 \\\\ 14 \end{bmatrix}
$$

Here the 1D array is treated as a column matrix or a row matrix based on whether it's on the left or the right side of the `@` operator. `targets` is also a 1D array.

#### Errors

```python
errors = predictions - targets
```

$$
\begin{bmatrix} 9 \\\\ 17 \\\\ 10 \\\\ 14 \end{bmatrix} - \begin{bmatrix} 12 \\\\ 20 \\\\ 13 \\\\ 19 \end{bmatrix} = \begin{bmatrix} -3 \\\\ -3 \\\\ -3 \\\\ -5 \end{bmatrix}
$$

`np.mean` does a sum and then divides by the number of values.

#### Slopes

```python
dw = 2 * (errors @ facts) / len(targets)
```

`dw` is the slope, and the slope equations we computed are of the form $2 \times \text{error} \times x$ (the facts). Here `errors` is a 1D array on the left of `@`, so it's treated as a row: each student's error multiplies that student's facts, and each column gets added up.

$$
2 \times \left( [-3, -3, -3, -5] \begin{bmatrix} 2 & 1 \\\\ 4 & 2 \\\\ 1 & 3 \\\\ 3 & 2 \end{bmatrix} \right) / n
$$

Each student's error times their facts:

$$
\begin{bmatrix} -6 & -3 \\\\ -12 & -6 \\\\ -3 & -9 \\\\ -15 & -10 \end{bmatrix} \xrightarrow{\text{add each column}} [-36, -28]
$$

$$
dw = 2 \times [-36, -28] / 4 = [-18, -14]
$$

$$
db = 2 \times \text{mean}([-3, -3, -3, -5]) = -7
$$

These are the first-step values the program uses: $w_1 = 3 + 0.05 \times 18 = 3.9$, $w_2 = 2 + 0.05 \times 14 = 2.7$ and $b = 1 + 0.05 \times 7 = 1.35$, which is the first line of the output.

So far our neuron predicts a number. What if we want a yes/no answer, like pass or fail? That needs an activation function: Part 3.
