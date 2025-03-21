Welcome to the 🌀FlowControl Wiki! [UNDER CONSTRUCTION]

## Contents of the Wiki
1. [[Home]]: homepage of the project
1. [[Getting started]]: installation tips
1. [[Code: basics]]: basic code description and usage
1. [[Code: advanced]]: additional code information and advanced usage 
1. [[Code: utility]]: utility functions surrounding the code
1. [[Numerical details]]: details on the implementation
1. [Third-party tools](https://github.com/williamjussiau/FlowControl/wiki/Third%E2%80%90party-tools): some third-party tools used for mesh generation and visualization
1. [[Examples]]: showcase of two examples
1. [[FAQ]]: frequently asked questions and debug ideas


## FlowControl 
The FlowControl toolbox is an open-source toolbox addressing the simulation and control of 2D incompressible flows. It aims at providing a user-friendly way to simulate flows with actuators and sensors, a possibility to readily define new use-cases and support for operators & frequency responses computations.

This page contains introductory information about the toolbox. For more in-depth content, feel free to consult [the Wiki](https://github.com/williamjussiau/FlowControl/wiki).


<p align="center">
<img src="illustrations/cylinder_stabilization.gif" alt="Animated GIF featuring the stabilization of the flow past a cylinder at Re=100. The self-sustained, periodic oscillations of the flow (known as vortex shedding) gradually disappear as the controller actuates the flow. The feedback controller uses a sensor in the wake and actuates the flow on the poles of the cylinder. More details are given below." width="500"/>
</p>

The toolbox is shipped with two benchmarks for flow control and allows for easy implementation of new cases.

<p align="center">
<img src="illustrations/cavity_stabilization.gif" alt="Animated GIF featuring the stabilization of the flow over an open cavity at Re=7500. The self-sustained, quasi-periodic oscillations of the flow gradually disappear as the controller actuates the flow. The feedback controller uses a wall stress sensor on the wall after the cavity, and actuates the flow with a volume force upstream of the cavity. More details are given below." width="500"/>
</p>

The core of the toolbox is in Python and relies on [FEniCS 2019.1.0](https://fenicsproject.org/) as a backend.

<p align="center">
<img src="illustrations/fenics_banner.png" alt="FEniCS Project banner, featuring a flame meshed with colorful elements and the text fenics project next to it." width="300"/>
</p>



## What the toolbox offers
### Simulation
+ By default, the toolbox integrates in time the
**Incompressible Navier-Stokes equations**. For a 2D flow defined by its velocity ${v}({x}, t) = [v_1({x}, t), v_2({x}, t)]$ and pressure $p({x}, t)$ inside a domain ${x} = [x_1, x_2] \in\Omega$, the equations read as follows:

```math
\left\{
\begin{aligned} 
&  \frac{\partial {v}}{\partial t} + ({v} \cdot \nabla){v} = -\nabla p +  \frac{1}{Re}\nabla^2 {v}    \\
&  \nabla \cdot {v} = 0
\end{aligned}
\right.
```
+ The only numerical parameter of the non-dimensional equations, the Reynolds number defined as $Re = \frac{UL}{\nu}$, balances convective and viscous terms.



### Actuation and sensing
The toolbox allows the user to define actuators for forcing and sensors to probe the flow. It also provides utility for controller design and implementation.



### Two benchmarks
Two canonical [oscillator flows](https://journals.aps.org/prfluids/pdf/10.1103/PhysRevFluids.1.040501) often used for control are shipped with the current code.
| Use-case | Description |
| ------   | ----------- |
| Cylinder | Flow past a cylinder at Re=100 |
| Cavity | Flow over an open cavity at Re=7500  |

### Examples of use of the toolbox
The following articles were based on previous versions of the code:
* [Jussiau, W., Leclercq, C., Demourant, F., & Apkarian, P. (2022). Learning linear feedback controllers for suppressing the vortex-shedding flow past a cylinder. _IEEE Control Systems Letters_, 6, 3212-3217.](https://hal.science/hal-03947469/document)
* [Jussiau, W., Leclercq, C., Demourant, F., & Apkarian, P. (2024). Data-driven stabilization of an oscillating flow with linear time-invariant controllers. _Journal of Fluid Mechanics_, 999, A86.](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/47548BEA53D115E1F70FC1F772F641DB/S0022112024009042a.pdf/data-driven-stabilization-of-an-oscillating-flow-with-linear-time-invariant-controllers.pdf)
* [Jussiau, W., Demourant, F., Leclercq, C., & Apkarian, P. (2025). Control of a Class of High-Dimensional Nonlinear Oscillators: Application to Flow Stabilization. IEEE Transactions on Control Systems Technology.](https://ieeexplore.ieee.org/abstract/document/10884641/)







## Roadmap
The current roadmap is as follows:
* Complete the documentation :book:,
* Refactor and release additional control-related tools,
* Update the project to [FEniCSx](https://fenicsproject.org/documentation/),
* Sort and check all utility functions,
* Implement general form for operator computation,
* Docker/venv/pip.



## Contact
:mailbox: william.jussiau@gmail.com




