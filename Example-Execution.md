**Build ASGarD with `-DASGARD_USE_MATLAB=ON` or no output will be displayed!**

* 1D Diffusion equation
https://github.com/project-asgard/asgard/blob/develop/src/pde/pde_diffusion1.hpp

Example PDE using the 1D Diffusion Equation. This example PDE is time dependent 
(although not all the terms are time dependent). This implies the need for
an initial condition.

PDE: $\frac{df}{dt} = \frac{d^2 f}{dx^2}$
Analytic solution: $\cos(\frac{\pi \cdot x}{2}) \exp(-\frac{\pi^2 \cdot t}{2})$

First, run ASGarD selecting the diffusion_1 PDE, implicit time advance, 1 time step, and real-space output every 1 time step.
```
./asgard -p diffusion_1 -i -n 1 --plot_freq 1
```
This matches the analytic solution at t=0. $f(0,0) = 1$ and $f(1,0) = 0$.

![diffusion_1](https://github.com/project-asgard/asgard/assets/5920552/1a9acdd6-b760-47f5-bcd3-a057fa3b2589)

Next, run for 1000 time-steps. After each calculation the figure will be updated.
```
./asgard -p diffusion_1 -i -n 1000 --plot_freq 10
```
![diffusion_1_1000](https://github.com/project-asgard/asgard/assets/5920552/964e19c2-c292-4827-af79-86ee5e0e2efd)

The final figure shows $f(0,t)$ decreasing with time, matching the analytic solution.

Lastly, let's increase the precision of this calculation. Increasing the number of legendre basis polynomials (`-d`) and the starting (`-l`) 
and maximum (`-m`) hierarchical levels (resolution) results in a denser grid.

```
./asgard -p diffusion_1 -n 1 -d 3 -l 4 -m 4 --plot_freq 1
```

![diffusion_1_d3_l4](https://github.com/project-asgard/asgard/assets/5920552/32ba2720-a7ad-4114-89dc-ec2fa0612a65)

```
./asgard -p diffusion_1 -n 1000 -d 3 -l 4 -m 4 --plot_freq 10
```

![diffusion_1_d3_l4_1000](https://github.com/project-asgard/asgard/assets/5920552/b0d46f43-b94b-4785-b255-4bbe4a258966)

Lastly, let's enable adaptivity with the `--adapt` option and set `--thresh 1e-4`.

```
 ./asgard -p diffusion_1 -n 1 -d 3 -l 5 -m 10 --adapt --thresh 1e-4 --plot_freq 1
```

![diffusion_1_adaptivity](https://github.com/project-asgard/asgard/assets/5920552/353b4b61-d690-424b-b901-41fea57cda11)

 The refined grid contains 12 elems or 36 DOF. Compared with the full grid solution

```
 ./asgard -p diffusion_1 -n 1 -d 3 -l 5 -m 10 -f --plot_freq 1
```

![diffusion_1_fg](https://github.com/project-asgard/asgard/assets/5920552/9f644767-6905-4944-8881-9fffdae0d844)

DOF / FG DOF = 36/96 =  0.375

* 2D Continuity Equation

Consider the continuity equation in two dimensions

$\frac{df}{dt} + v_x \cdot \frac{df}{dx} + v_y \cdot \frac{df}{dy} = 0$

with analytic solution

$f(x,y,t) =  \cos(\pi * x) \cdot \cos(2 \pi * y) \cdot \sin(2 \cdot t)$

Use the `-p continuity_2` option to select the 2D continuity equation. Let's start with a higher precision calculation. Notice that in 2 dimensions and the starting (`-l`) and maximum (`-m`) hierarchical levels (resolution) take a string containing two values.

First, start with `-n 1` to get the initial values at t=0.
 
```
./asgard -p continuity_2 -n 1 -d 3 -l "4 4" -m "4 4"
```
![continuity_2d_min](https://user-images.githubusercontent.com/5920552/218197759-83098292-c569-4101-a13e-5f803220f340.svg)

We note that the y-axis is multiplied $\pm10^{-3}$ and therefore is in agreement with of analytic solution of 0.

Next, we run for 627 time steps, which should display the greatest amplitude.

```
./asgard -p continuity_2 -n 627 -d 3 -l "4 4" -m "4 4"
```

The slices are slightly offset from 0. At $y=0.125$, we see the amplitude matches $\cos(2 \cdot \pi \cdot 0.125) = 0.707$ At $x=0.0625$, we see the amplitude matches $\cos(\pi \cdot 0.0625) = 0.981$.

![continuity_2d_max](https://user-images.githubusercontent.com/5920552/218197764-5efcdcb1-27ad-442c-bc09-b44031ff0163.svg)

<!--https://github.com/project-asgard/asgard/blob/develop/src/pde/pde_continuity1.hpp

The "continuity 1d" PDE

1D test case using the Continuity Equation, i.e.,
$\frac{df}{dt} + \frac{df}{dx} = 0$

solution: $f(x,t) = \cos(2 \pi \cdot x) \cdot \sin(2 \pi \cdot t)$

Physical intuition behind this equation:

Let's rewrite the equation as
     -df/dt = df/dx.
This relates the change in f over time to the change in f over space.
More specifically, this equation says that the amount that f decreases by
over time is equivalent to the amount of f that escapes from the region.
In other words, f decreases over time at some location if f diverges from
that location (i.e., if there is a source there). In this case, the
divergence, df/dx, is 1-dimensional. Equivalently, one can negate both sides
to write the equation in terms of the convergence, -df/dx:
      df/dt = -df/dx.
This says that f increases over time at a point if f converges to that point
(i.e., if there is a sink there).

In a slightly more complex sense, let's consider the continuity equation that
is explicitly evaluated at a specific point, x', on some 1-dimensional grid:
      -df(x')/dt = df(x')/dx.
This says that when our code takes a discrete time step, dt, then the value
of f at x=x', f(x'), changes by df(x'). Importantly, in this equation,
-df(x')/dt = df(x')/dx, which implies that the df(x') with respect to time is
exactly compensated by a -df(x') with respect to space. The Continuity
Equation is thus an example of a conservation law. The amount of f(x') that
changes from one point of time to another does not disappear, the value is
simply displaced to a location x'+dx. In the case of a fluid (e.g. water)
that's flowing, this means that the amount of mass at some location will
change over time since the fluid is displaced over the neighboring region.

![continuity_1](https://user-images.githubusercontent.com/5920552/209234308-0548d08b-4d5c-4b28-afff-60020038e41f.svg)
![continuity_1_d6,_l6](https://user-images.githubusercontent.com/5920552/209234309-d7f8a14c-cb3b-4fd2-9517-3d1006c83162.svg) -->