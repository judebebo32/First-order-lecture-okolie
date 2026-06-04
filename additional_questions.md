# Additional Questions

## When does accumulation become zero?

Accumulation becomes zero at steady state. At steady state, the amount of material inside the system no longer changes with time:

$$
\frac{dM}{dt}=0
$$

For the mixing tank problem,

$$
0=1000-0.05M
$$

so

$$
M=20000\text{ g}
$$

and

$$
C=\frac{20000}{1000}=20\text{ g/L}
$$

## Can accumulation be negative?

Yes. Accumulation is negative when the amount of material inside the system is decreasing with time.

For example, if more disinfectant leaves the tank than enters, then

$$
\frac{dM}{dt}<0
$$

## What if generation and consumption are not zero?

The full material balance is

$$
\text{Accumulation}=\text{Input}-\text{Output}+\text{Generation}-\text{Consumption}
$$

If generation is greater than consumption, the species builds up faster.

If consumption is greater than generation, the species increases more slowly or may decrease.

If generation equals consumption, the two terms cancel.

## When do generation and consumption occur?

### No generation and no consumption

The species enters, mixes, and leaves, but nothing creates or destroys it. This is the original disinfectant mixing tank problem.

### Consumption only

Suppose disinfectant reacts with bacteria in the tank:

$$
\text{Disinfectant} + \text{Bacteria} \rightarrow \text{Inactive products}
$$

The disinfectant is consumed.

A first-order consumption model could be written as

$$
R=kM
$$

### Generation only

Suppose a byproduct is formed by a reaction:

$$
A\rightarrow B
$$

If we are tracking species $B$, then $B$ is generated.

### Both generation and consumption

This occurs when a species is an intermediate:

$$
A\rightarrow B\rightarrow C
$$

If we are tracking $B$, then $A\rightarrow B$ generates $B$, while $B\rightarrow C$ consumes $B$.
