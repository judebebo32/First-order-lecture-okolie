# Chemical Engineering Application: Mixing Tank

A pharmaceutical company is preparing a disinfectant solution in a 1000-L continuously stirred tank. Initially, the tank contains pure water. A feed stream containing 20 g/L disinfectant enters at 50 L/min and leaves at the same flow rate. Let $M(t)$ be the disinfectant mass in the tank. Assume the tank is perfectly mixed. Develop the governing ODE and determine the disinfectant concentration in the tank after 30 min.

## Given information

| Quantity | Symbol | Value |
|---|---:|---:|
| Tank volume | $V$ | $1000$ L |
| Inlet flow rate | $Q_{in}$ | $50$ L/min |
| Outlet flow rate | $Q_{out}$ | $50$ L/min |
| Inlet disinfectant concentration | $C_{in}$ | $20$ g/L |
| Initial tank concentration | $C(0)$ | $0$ g/L |
| Initial disinfectant mass | $M(0)$ | $0$ g |

Because the inlet and outlet flow rates are equal, the tank volume remains constant.

## General material balance

$$
\text{Accumulation}=\text{Input}-\text{Output}+\text{Generation}-\text{Consumption}
$$

For this problem, no disinfectant is produced or destroyed inside the tank. Therefore,

$$
\text{Generation}=0, \qquad \text{Consumption}=0
$$

so

$$
\text{Accumulation}=\text{Input}-\text{Output}
$$

## Material balance table

| Term | Expression | Unit |
|---|---:|---:|
| Accumulation | $\dfrac{dM}{dt}$ | g/min |
| Input | $Q_{in}C_{in}=50(20)=1000$ | g/min |
| Output | $Q_{out}C(t)=50\left(\dfrac{M(t)}{1000}\right)=0.05M$ | g/min |
| Generation | $0$ | g/min |
| Consumption | $0$ | g/min |

## Governing ODE

Using the material balance,

$$
\frac{dM}{dt}=1000-0.05M
$$

or

$$
\frac{dM}{dt}+0.05M=1000
$$

with

$$
M(0)=0
$$

## Solve using the integrating factor method

The standard form is

$$
\frac{dM}{dt}+P(t)M=Q(t)
$$

where

$$
P(t)=0.05, \qquad Q(t)=1000
$$

The integrating factor is

$$
\mu(t)=e^{\int 0.05\,dt}=e^{0.05t}
$$

Multiply the ODE by $e^{0.05t}$:

$$
e^{0.05t}\frac{dM}{dt}+0.05e^{0.05t}M=1000e^{0.05t}
$$

The left-hand side is the derivative of a product:

$$
\frac{d}{dt}\left(e^{0.05t}M\right)=1000e^{0.05t}
$$

Integrate both sides:

$$
e^{0.05t}M=\int 1000e^{0.05t}\,dt+C
$$

$$
e^{0.05t}M=20000e^{0.05t}+C
$$

Divide by $e^{0.05t}$:

$$
M(t)=20000+Ce^{-0.05t}
$$

Apply the initial condition:

$$
M(0)=0
$$

$$
0=20000+C
$$

$$
C=-20000
$$

Therefore,

$$
M(t)=20000-20000e^{-0.05t}
$$

$$
M(t)=20000\left(1-e^{-0.05t}\right)
$$

## Determine the concentration after 30 min

The tank concentration is

$$
C_{tank}(t)=\frac{M(t)}{V}=\frac{M(t)}{1000}
$$

Therefore,

$$
C_{tank}(t)=20\left(1-e^{-0.05t}\right)
$$

At $t=30$ min:

$$
C_{tank}(30)=20\left(1-e^{-0.05(30)}\right)
$$

$$
C_{tank}(30)=20\left(1-e^{-1.5}\right)
$$

$$
C_{tank}(30)=15.54\text{ g/L}
$$

```{important}
The requested concentration is the disinfectant concentration inside the tank after 30 min. Because the tank is perfectly mixed, the outlet concentration is equal to the tank concentration at that time.
```
