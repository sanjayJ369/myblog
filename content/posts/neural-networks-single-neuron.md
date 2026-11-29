---
title: "Neural Networks: Training a Single Neuron by Hand"
date: 2026-11-29
draft: true
math: true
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
\frac{dy}{dx} = 3(2x - 5)^2 \times 2 = 6(4x^2 + 25 - 20x)
$$

At $x = 3$:

$$
6\left(4(3)^2 + 25 - 60\right) = 6(36 + 25 - 60) = 6(61 - 60) = 6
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
z = x_1 w_1 + x_2 w_2 + \dots + b
$$

Mapping this to our example:

- $x_1$ = hours studied
- $x_2$ = hours slept
- $w_1$ = how much hours studied affects the score
- $w_2$ = how much hours slept affects the score
- $b$ = baseline score the student will get if they didn't study and didn't sleep

{{< svg "2026-11-29-neural-networks/neuron.svg" "A single neuron with two inputs, their weights and a bias" >}}

### Making a Prediction

The neuron starts out with random weights, so usually its first predictions are bad. Let's give random values to the weights and bias:

$$
w_1 = 3, \quad w_2 = 2, \quad b = 1
$$

Now let's predict what the student will score if they slept for an hour and studied for two, i.e. $x_1 = 2$ and $x_2 = 1$:

$$
z = x_1 w_1 + x_2 w_2 + b = (2)(3) + (1)(2) + 1 = 6 + 2 + 1 = 9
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

If we plot these points we get a U-shaped curve: the loss curve. The lowest point is the best, as we want minimum loss. The $-12$ we computed tells us how steep the curve tilts at $w_1 = 3$, i.e. the slope.

{{< svg "2026-11-29-neural-networks/loss-curve.svg" "Loss against w₁. The slope at w₁ = 3 is −12, and the minimum is at w₁ = 4.5" >}}

We know we need to increase the value, but by how much? What if we add the slope value (12) itself to the weight? Then our weight would be $12 + 3 = 15$, and from the graph above we can see it would overshoot and increase the loss.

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

This is how we tune the values of all the weights. We compute each one's partial derivative, then nudge it based on the slope and the learning rate. We repeat this with all training examples, many times, until the loss stops decreasing. The weights and biases we end up with are the ones that make reasonable predictions.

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

With $L = (z - t)^2$, the partial derivatives are:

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

### Program to Do the Same Thing

<!-- TODO: the notes end at this heading; add the program here. -->
