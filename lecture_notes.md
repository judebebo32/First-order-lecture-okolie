# Lecture Notes

## General form

A first-order linear differential equation has the form

$$
\frac{dy}{dx}+P(x)y=Q(x)
$$

where $P(x)$ and $Q(x)$ are functions of $x$. In some problems, they may be constants.

## Why is this a first-order ODE?

It is first-order because the highest derivative present is the first derivative, $dy/dx$.

## Why is it linear?

It is linear because $y$ and its derivative appear only to the first power and are not multiplied by each other. For example,

$$
\frac{dy}{dx}+2y=x
$$

is linear, but

$$
y\frac{dy}{dx}+2y=x
$$

is nonlinear because $y$ multiplies $dy/dx$.

## Homogeneous case

If $Q(x)=0$, the equation becomes homogeneous:

$$
\frac{dy}{dx}+P(x)y=0
$$

This can often be solved by separation of variables.

## Nonhomogeneous case

If $Q(x)\neq 0$, the equation is nonhomogeneous:

$$
\frac{dy}{dx}+P(x)y=Q(x)
$$

A systematic method for solving this equation is the integrating factor method.

## Integrating factor

The integrating factor is denoted by $\mu(x)$ and defined as

$$
\mu(x)=e^{\int P(x)\,dx}
$$

Multiplying the entire differential equation by $\mu(x)$ gives

$$
\mu(x)\frac{dy}{dx}+\mu(x)P(x)y=\mu(x)Q(x)
$$

The left-hand side becomes the derivative of a product:

$$
\frac{d}{dx}\left[\mu(x)y\right]=\mu(x)Q(x)
$$

Then integrate both sides:

$$
\mu(x)y=\int \mu(x)Q(x)\,dx+C
$$

Finally, solve for $y$:

$$
y=\frac{1}{\mu(x)}\left[\int \mu(x)Q(x)\,dx+C\right]
$$

```{tip}
Always put the ODE in standard form before finding the integrating factor.
```
