# Worked Examples

## Example 1

Solve

$$
\frac{dy}{dt}+2y=t^2e^{2t}
$$

### Step 1: Identify $P(t)$ and $Q(t)$

$$
P(t)=2, \qquad Q(t)=t^2e^{2t}
$$

### Step 2: Find the integrating factor

$$
\mu(t)=e^{\int 2\,dt}=e^{2t}
$$

### Step 3: Multiply through by the integrating factor

$$
e^{2t}\frac{dy}{dt}+2e^{2t}y=t^2e^{4t}
$$

The left-hand side is

$$
\frac{d}{dt}\left(e^{2t}y\right)=t^2e^{4t}
$$

### Step 4: Integrate

$$
e^{2t}y=\int t^2e^{4t}\,dt+C
$$

Thus,

$$
y=e^{-2t}\left(\int t^2e^{4t}\,dt+C\right)
$$

## Example 2

Solve

$$
\frac{dy}{dt}-y=3e^t
$$

### Step 1: Identify $P(t)$ and $Q(t)$

$$
P(t)=-1, \qquad Q(t)=3e^t
$$

### Step 2: Find the integrating factor

$$
\mu(t)=e^{\int -1\,dt}=e^{-t}
$$

### Step 3: Multiply through

$$
e^{-t}\frac{dy}{dt}-e^{-t}y=3
$$

The left-hand side is

$$
\frac{d}{dt}\left(e^{-t}y\right)=3
$$

### Step 4: Integrate and solve

$$
e^{-t}y=3t+C
$$

$$
y=e^t(3t+C)
$$
