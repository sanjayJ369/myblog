---
title: "Neural Networks 101: One Neuron (Part 1)"
date: 2026-11-29
draft: false
build:
  list: never
math: true
mathStyle: sketch
aliases: ["/posts/neural-networks-single-neuron/"]
categories:
  - Machine Learning
tags: ["learn", "machine-learning", "neural-networks"]
---

These are my notes on the very basics of neural networks: the bit of calculus you need, what a single neuron is, and how it learns its weights using gradient descent. I work through one small example by hand from start to finish.

### Derivatives

A derivative tells us the rate at which $y$ changes as $x$ changes, at a particular point.

When one function is inside another, $y = f(u)$ and $u = g(x)$, we use the **chain rule**:

$$
\frac{dy}{dx} = \frac{dy}{du} \times \frac{du}{dx}
$$

**Example 1:** $y = (3x + 1)^2$ at $x = 1$

$$
\frac{dy}{dx} = 2(3x + 1) \times 3 = 18x + 6
$$

At $x = 1$: $18 + 6 = 24$.

**Example 2:** $y = (2x - 5)^3$ at $x = 3$

$$
\frac{dy}{dx} = 3(2x - 5)^2 \times 2
$$

At $x = 3$, the inside is $u = 2x - 5 = 1$, so:

$$
\frac{dy}{dx} = 3(1)^2 \times 2 = 6
$$

### Partial Derivatives

When there are many variables affecting each other, partial derivatives help us find the rate of change of a given variable with respect to another variable at a particular point, **holding all the other variables constant**.

$$
f(x, y) = x^2 y + 3y
$$

$$
\frac{\partial f}{\partial x} = 2xy \qquad \text{rate of change of the function w.r.t. } x
$$

$$
\frac{\partial f}{\partial y} = x^2 + 3 \qquad \text{rate of change of the function w.r.t. } y
$$

At $x = 2, y = 1$:

$$
\frac{\partial f}{\partial y} = x^2 + 3 = 2^2 + 3 = 4 + 3 = 7
$$

### Matrix Multiplication

$$
A = \begin{bmatrix} 1 & 2 \\\\ 3 & 4 \end{bmatrix} \qquad B = \begin{bmatrix} 5 & 6 \\\\ 7 & 8 \end{bmatrix}
$$

$$
A \times B = \begin{bmatrix} 5 + 14 & 6 + 16 \\\\ 15 + 28 & 18 + 32 \end{bmatrix} = \begin{bmatrix} 19 & 22 \\\\ 43 & 50 \end{bmatrix}
$$

The same thing in NumPy:

```python
# matrix multiplication in numpy
import numpy as np

A = np.array([[1, 2],
              [3, 4]])
B = np.array([[5, 6],
              [7, 8]])

print(A @ B)  # @ means matrix multiply
# [[19 22]
#  [43 50]]

print(A.shape)
# (2, 2)
```

### A Single Neuron

A single neuron has 4 main parts:

- Inputs ($x$)
- Weights ($w$)
- Bias ($b$)
- Output / prediction ($z$)

Assume we need to predict a student's marks based on the hours they studied and the hours they slept.

**Inputs ($x$):** these are the facts that we feed into the neuron. Say $x_1$ = hours studied and $x_2$ = hours slept.

**Weights ($w$):** they tell us *"how much does this input matter?"* A big $w$ means the input strongly affects the output. A negative $w$ means it affects the output negatively, that is, a negative correlation.

**Bias ($b$):** a baseline value that gets added to the prediction regardless of the input. It's like how much a student would score with zero sleep and zero study.

**Output ($z$):** the neuron's prediction. We multiply each input with its weight, add them up, and add the bias:

$$
z = w_1 x_1 + w_2 x_2 + \dots + b
$$

Mapping this to our example:

- $x_1$ = hours studied
- $x_2$ = hours slept
- $w_1$ = how much hours studied affects the score
- $w_2$ = how much hours slept affects the score
- $b$ = baseline score the student will get if they didn't study and didn't sleep

{{< svg "2026-11-29-neural-networks/neuron.svg" "A single neuron with two inputs, their weights and a bias. What will z be?" >}}

### Making a Prediction

The neuron starts out with random weights, so usually its first predictions are bad. Let's give random values to the weights and bias:

$$
w_1 = 3, \quad w_2 = 2, \quad b = 1
$$

Now let's predict what the student will score if they slept for an hour and studied for two, i.e. $x_1 = 2$ and $x_2 = 1$:

$$
z = w_1 x_1 + w_2 x_2 + b = (3)(2) + (2)(1) + 1 = 6 + 2 + 1 = 9
$$

Now say the student actually scored **12**, and our prediction was **9**. Here 12 is the **target** value ($t$) and 9 is the **predicted** value ($z$).

How good was our guess?

$$
\text{error} = z - t = 9 - 12 = -3
$$

The error tells us how far off we are and in which direction. Our prediction was too low by 3, so we need to tune our weights and bias such that we get a value closer to 12.

$$
\text{loss} = (z - t)^2 = (-3)^2 = 9
$$

The loss gives us a single number which we try to make small.

#### Why square the error?

Why not just use the error, $z - t$, as the loss? Two problems:

1. **Errors cancel out when we add them.** If one prediction is 3 too low (error $-3$) and another is 3 too high (error $+3$), adding them gives $0$. That looks perfect, even though both were wrong.
2. **There's no proper minimum.** If $\text{loss} = z - t$, we could "minimise" it by predicting $-1{,}000{,}000$. The number keeps getting smaller forever.

Squaring fixes both. Every error becomes positive, so nothing cancels: $(-3)^2 + (3)^2 = 18$. And the smallest possible value is $0$, reached exactly when the prediction equals the target.

We can think of the loss as a penalty: $0$ means we did perfectly, and larger values mean we did worse. Squaring also makes big mistakes cost much more than small ones: being off by 1 costs 1, but being off by 10 costs 100.

### How Do We Tune the Values?

There are two main questions:

1. How do I update each value, and by how much?
2. There are infinite combinations, right?

#### Q1. How do I update each value, and by how much?

We use the partial derivatives of the loss:

$$
\frac{\partial L}{\partial w_1}, \quad \frac{\partial L}{\partial w_2}, \quad \frac{\partial L}{\partial b}
$$

What does $\frac{\partial L}{\partial w_1}$ indicate? It tells us how much the loss changes with a change in the weight. So if $\frac{\partial L}{\partial w_1} = -3$, it means the loss is reduced by about 3 if we increase the weight by 1 unit (for small changes).

The partial derivative gives us two things:

1. **Direction:** should we increase or decrease the weight to reduce the loss?
2. **By how much:** how big of an effect will it have on the loss?

Applying this to our student example, we have $x_1 = 2$, $x_2 = 1$, $t = 12$, $w_2 = 2$, $b = 1$, and we only vary $w_1$:

$$
z = w_1 x_1 + w_2 x_2 + b = 2w_1 + 3
$$

$$
L = (z - t)^2 = (2w_1 + 3 - 12)^2 = (2w_1 - 9)^2
$$

$$
\frac{\partial L}{\partial w_1} = 2(2w_1 - 9) \times 2 = 4(2w_1 - 9) = 8w_1 - 36
$$

At $w_1 = 3$:

$$
\frac{\partial L}{\partial w_1} = 8(3) - 36 = 24 - 36 = -12
$$

The **minus** in $-12$ tells us that if we increase $w_1$, the loss decreases. The **12** tells us that for a small change in weight, the change in loss is pretty high: a tiny change in $w_1$ changes the loss about 12 times as much. For example, moving $w_1$ from 3 to 3.01 drops the loss by about 0.12.

If we compute the output and the loss at several points:

| $w_1$ | $z = 2w_1 + 3$ | $L = (z - 12)^2$ |
|---|---|---|
| 3 | 9 | 9 |
| 4 | 11 | 1 |
| 4.5 | 12 | 0 |
| 5 | 13 | 1 |
| 6 | 15 | 9 |

Here, if we assume all the other values are constant for the given $x_1$ and $x_2$, then when $w_1$ is 4.5 the output is 12, which is equal to our target, and the loss is zero.

If we plot these points we get a U-shaped curve: the loss curve. The lowest point is the best, as we want minimum loss. The $-12$ we computed tells us how steep the curve tilts at $w_1 = 3$, i.e. the slope. Drag along the curve below to check the slope at any point.

{{< loss-curve >}}

We know we need to increase the value, but by how much? What if we add the slope value (12) itself to the weight? Then our weight would be $12 + 3 = 15$, and as the graph shows (press **jump**), it overshoots and the loss goes from 9 up to 441.

The slope only tells us how steep the curve is at our current position. Our goal is to reach the minimum of the loss. Notice that the curve flattens out near the minimum, so the slope gets smaller and smaller as we approach it, and is steep when we're far away. That's exactly what we want: big steps when we're far from the minimum and smaller, careful steps when we're close.

So we step in proportion to the slope. But the slope alone is too large a step (it overshoots), so we multiply it by a small constant called the **learning rate** $\eta$:

$$
w \leftarrow w - \eta \frac{\partial L}{\partial w}
$$

Now let's update our weight, assuming the learning rate is 0.1:

$$
w_1 \leftarrow 3 - (0.1)(-12) = 3 - (-1.2) = 3 + 1.2 = 4.2
$$

We are closer to the minimum. If we apply the same formula again:

$$
\frac{\partial L}{\partial w_1} = 8w_1 - 36 = 8(4.2) - 36 = -2.4
$$

The slope is now way less.

$$
w_1 \leftarrow 4.2 - (0.1)(-2.4) = 4.2 + 0.24 = 4.44
$$

#### Q2. Don't we have infinite combinations?

With only student A, the result was 12, and both $w_1 = 4.5, w_2 = 2, b = 1$ and $w_1 = 3, w_2 = 2, b = 4$ (and many more) satisfy it.

But now add another student, student B, who studied 4 hours, slept 2 hours and scored 20:

- $w_1 = 4.5, w_2 = 2, b = 1$ gives $4.5(4) + 2(2) + 1 = 23$, which is wrong, so we rule it out.
- $w_1 = 3, w_2 = 2, b = 4$ gives $3(4) + 2(2) + 4 = 20$, exactly right.

By considering further students, we eliminate combinations that only fit by luck. With enough data, we will be left with weights and biases that fit all the students best.

### Back to Our Problem

Now we update all the weights and the bias together.

$$
z = w_1 x_1 + w_2 x_2 + b
$$

Initial values: $w_1 = 3$, $w_2 = 2$, $b = 1$, with $x_1 = 2$, $x_2 = 1$ and the actual result (target $t$) $= 12$.

$$
z = (3)(2) + (2)(1) + 1 = 6 + 2 + 1 = 9
$$

$$
\text{error} = z - t = 9 - 12 = -3 \qquad \text{loss} = (\text{error})^2 = (-3)^2 = 9
$$

Where do the general formulas come from? The chain rule from the start of the post: $L$ depends on $z$, and $z$ depends on $w_1$, so

$$
\frac{\partial L}{\partial w_1} = \frac{\partial L}{\partial z} \cdot \frac{\partial z}{\partial w_1} = 2(z - t) \cdot x_1
$$

In the same way $\frac{\partial z}{\partial w_2} = x_2$ and $\frac{\partial z}{\partial b} = 1$. So the partial derivatives are:

**Tuning weight 1**

$$
\frac{\partial L}{\partial w_1} = 2(z - t)(x_1) = 2(-3)(2) = -12
$$

**Tuning weight 2**

$$
\frac{\partial L}{\partial w_2} = 2(z - t)(x_2) = 2(-3)(1) = -6
$$

**Tuning the bias**

$$
\frac{\partial L}{\partial b} = 2(z - t)(1) = 2(-3) = -6
$$

With learning rate $\eta = 0.1$:

$$
w_1 \leftarrow w_1 - \eta \frac{\partial L}{\partial w_1} = 3 - (0.1)(-12) = 3 + 1.2 = 4.2
$$

$$
w_2 \leftarrow w_2 - \eta \frac{\partial L}{\partial w_2} = 2 - (0.1)(-6) = 2 + 0.6 = 2.6
$$

$$
b \leftarrow b - \eta \frac{\partial L}{\partial b} = 1 - (0.1)(-6) = 1 + 0.6 = 1.6
$$

New prediction with the tuned values:

$$
z = (4.2)(2) + (2.6)(1) + 1.6 = 12.6
$$

$$
\text{error} = 12.6 - 12 = 0.6 \qquad \text{loss} = (0.6)^2 = 0.36
$$

Our loss went from **9 → 0.36**.

This is how we tune all the weights and biases: we compute each one's partial derivative, nudge it against its slope scaled by the learning rate, and repeat this over all the training examples, many times, until the loss stops decreasing. This whole process is called **gradient descent**. "Gradient" is the collection of all the slopes, and "descent" is walking downhill on the loss.

### Program to Do the Same Thing

```python
import numpy as np

# taking our student example
# the student studied for 2hr and slept for 1hr and scored 12
facts = np.array([2.0, 1.0])
target = 12
weights = np.array([3.0, 2.0])
bias = 1
learning_rate = 0.1

startw = weights.copy()
startb = bias
for i in range(5):  # tuning the weights and bias 5 times
    # predict value based on facts
    prediction = facts @ weights + bias

    # calculate error
    error = prediction - target

    # calculate loss
    loss = error * error

    # calculate slopes (the below is from our calculations)
    dw1 = 2 * (prediction - target) * facts[0]
    dw2 = 2 * (prediction - target) * facts[1]
    db = 2 * (prediction - target)

    # update weights and bias
    weights[0] = weights[0] - learning_rate * dw1
    weights[1] = weights[1] - learning_rate * dw2
    bias = bias - learning_rate * db

    print(i, prediction, loss, weights, bias)

print("start:", startw, startb)
print("end:  ", weights, bias)
```

Output:

```text
0 9.0 9.0 [4.2 2.6] 1.6
1 12.6 0.3599999999999996 [3.96 2.48] 1.4800000000000002
2 11.88 0.014399999999999812 [4.008 2.504] 1.504
3 12.024 0.0005759999999999584 [3.9984 2.4992] 1.4992
4 11.9952 2.3039999999994924e-05 [4.00032 2.50016] 1.50016
start: [3. 2.] 1
end:   [4.00032 2.50016] 1.50016
```

The first two rows are exactly what we worked out by hand: a prediction of 9 with loss 9, then 12.6 with loss 0.36. After five steps the prediction is 11.9952 and the loss is almost zero.

### Something interesting

There were infinitely many combinations of weights and bias that predict 12, yet our program landed on $(4, 2.5, 1.5)$, and it lands there every time we run it. Why that one?

In 3D, every combination of $(w_1, w_2, b)$ that predicts exactly 12 sits on a flat plane: $2w_1 + w_2 + b = 12$. Both $(4, 2.5, 1.5)$ and $(3, 2, 4)$ are on it.

At every step we subtract learning rate × slope from each value. And every slope has the same form: one number, $2(z - t)$, times that value's input:

$$
\text{slopes} = 2(z - t) \times (x_1, x_2, 1) = 2(z - t) \times (2, 1, 1)
$$

The number $2(z - t)$ changes every step, but $(2, 1, 1)$, the student's facts, never does. So every step moves in the same direction, and the path is a straight line. Check: end − start $= (4, 2.5, 1.5) - (3, 2, 1) = (1, 0.5, 0.5)$, which is exactly $\frac{1}{2} \times (2, 1, 1)$.

That straight line hits the plane at one particular point, so where we start decides where we land. Start from $(0, 0, 0)$ instead and you land at $(4, 2, 2)$, another perfect answer.

{{< descent-3d >}}

This only happens because we have one neuron and one student. With more students, each one pushes in a different direction, the path bends, and the extra data rules out most of the "perfect" answers. That's Part 2.
