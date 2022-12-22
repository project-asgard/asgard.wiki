**Build ASGarD with `-DASGARD_USE_MATLAB=ON` or no output will be displayed!**

* Diffusion
https://github.com/project-asgard/asgard/blob/develop/src/pde/pde_diffusion1.hpp

Example PDE using the 1D Diffusion Equation. This example PDE is time dependent 
(although not all the terms are time dependent). This implies the need for
an initial condition.

PDE: df/dt = d^2 f/dx^2
Analytic solution: cos(pi/2 * x)exp(-pi^2/2 *t)

First, run ASGarD selecting the diffusion_1 PDE and 1 time step.
```
./asgard -p diffusion_1 -n 1
```
This matches the analytic solution at t=0. f(0,0) = 1 and f(1,0) = 0.

![diffusion_1](https://user-images.githubusercontent.com/5920552/209232228-9d4da480-06bb-4436-8c61-22bc0ebd9a94.svg)

Next, run for 1000 time-steps. After each calculation the figure will be updated.
```
./asgard -d diffusion_1 -n 1000
```

![diffusion_1_1000](https://user-images.githubusercontent.com/5920552/209232231-8a7b2a3e-c4e1-4b86-82aa-febc37211e5f.svg)

The final figure shows f(0,t) decreasing with time, matching the analytic solution.

Lastly, let's increase the precision of this calculation. Increasing the number of legendre basis polynomials (`-d`) and the starting (`-l`) 
and maximum (`-m`) hierarchical levels (resolution) results in a denser grid.

```
./asgard -d diffusion_1 -n 1 -d 3 -l 4 -m 4
```

![diffusion_1_d3_l4](https://user-images.githubusercontent.com/5920552/209232233-fcc89327-0ee5-49d5-b411-71d01353ecb8.svg)

* Continuity
https://github.com/project-asgard/asgard/blob/develop/src/pde/pde_continuity1.hpp

The "continuity 1d" PDE

1D test case using the Continuity Equation, i.e.,
df/dt + df/dx = 0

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

Note that f can represent various physical quantities and f can be either a
vector or scalar field. f can be be mass density (a scalar) in the case of
hydrodynamics; it can be charge density (a scalar) in the case of
electrodynamics; and it can even be the electromagnetic energy density (a
scalar) that is stored in electric and magnetic fields, as in the case of
electromagnetism (see Poynting's Theorem).