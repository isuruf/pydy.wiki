* **Name:** Jim Crist

* **University:** University of Minnesota - Twin Cities

* **Email:** Crist042@umn.edu

* **GitHub username:** jcrist

## Bio

I'm a master's student at the University of Minnesota studying Mechanical Engineering.
My research is focused on dynamic systems and controls, and makes heavy use of the
scientific python stack. A common workflow I use is to derive the system dynamics
in `sympy`, simulate in `scipy`, collect data for system identification using a custom
python tool, and then develop a controller using `python-control`. I find it exciting
that most of my work can be done using such excellent open source tools, and would
love to contribute to the development and improvement of this system.

# The Project

## Overview

The code provided in `sympy.physics.mechanics` currently makes it very easy to
generate the equations of motion (EOM) for the dynamics of rigid, multibody systems.
However, these EOM are typically nonlinear in nature, and can be quite lengthy.
For analysis, linearizing the equations about equilibrium points, or varying states
is desired. Linearized equations are exceptionally useful because:

- They reduce the computational complexity of analysis and simulation
- They allow for traditional stability analysis via eigenvalue decomposition
- They are often used in control theory for controller design and analysis

Nonlinear equations can typically be written in the following form:

`Derivative(x, t) = f(t, x, u)`

where t is time, x is the system state, and u is the input to the system. For
unconstrained systems (systems, where the states are only functions of time, and
not of each other), linearization is as simple as taking the jacobian of `f(t, x, u)` with
respect to x and u:

`Derivative(x, t) = f(t, x_eq, u_eq) + f.jacobian(x).subs(zip(x.row_join(u), x_eq.row_join(u_eq)))*(x-x_eq) + f.jacobian(u).subs(zip(x.row_join(u), x_eq.row_join(u_eq)))*(u-u_eq)`

However, if there are constraints, then linearization becomes more complicated, due
to the need to implement the chain rule [1]. The intent of this project is to
create a linearization routine capable of handling multiple varieties of systems
of equations correctly, in a way transparent to the user.

## Implementation

The project would comprise of the development of three things:

**1.) A Linearization Function, and Class**

A `linearize` function will be developed. It will work much like the current `solve`
function does, having multiple sub methods and control paths for different system
types. It be able to handle the following system types:

1. Unconstrained systems

    These are systems that have no constraints, and can be solved using the traditional Taylor series and
    jacobian method.

2. Systems with holonomic constraints
3. Systems with non-holonomic constraints

    \#2 and \#3 are systems that are include relations between the states, and require a more rigorous 
    approach to linearize properly. Methods for doing this are discussed in length in [1], [3], and [4].

4. EOM presented in forms other than `Derivative(x, t) = f(t, x, u)`

    In general, the EOM shouldn't need to be presented in this form to be properly linearized, and in many
    cases it may be easier to solve for a different form. For example, the derived EOM may be found as
    `M*Derivative(x, t) = F`. For large systems, the symbolic inversion of `M` into 
    `Derivative(x,t) = M.inv()*F` would be time consuming. Thus, it would be desirable to develop a robust
    linearization method that could handle this case, as well as many other different forms.

5. Linearization about subsets of the state vector [4]
   
    In some cases, linearization about just a subset of a state vector, or about a user defined state
    vector that differs from the internal model state held in sympy may be desirable. For example, suppose
    the EOM were derived in terms of x and y coordinates, but the user would like to linearize about the
    state vector `Matrix([rho, theta])`, where `rho = sqrt(x**2 + y**2` and `theta = atan2(y, x)`.
    Methods for linearization about state vector subsets, and transformed states is discussed in [4].

6. Piecewise Nonlinearities
    
    A real world example of these would be motion constraints due to collisions. Consider for example the
    EOM for a bouncing ball. The force acting on the ball from the floor is a piecewise nonlinear function,
    as it changes discretely depending on if the ball is currently making contact. These may be difficult
    to generalize for, and some research would need to be done to handle these properly in a robust manner.

The call signature will be similar to:

`linearize(expression, *args, **kwargs)`

This would allow for input of different types (just a vector of ODEs, ODEs and a state vector, etc...),
as well as hints if facts about the system are known (nature of constraints, etc). 
The hints would be kwargs, and should not be necessary but may reduce computation time.

For example, suppose the user has a system of ODEs and DAEs (constraints), as well as a state
vector (x) and input vector (u). `linearize` would then be called as:

`linearize(expression, x, u)`

If the linearization point is known (x_eq, u_eq), this could also be specified:

`linearize(expression, (x, x_eq), (u, u_eq))`

Note that this function need not be specific to `sympy.physics.mechanics`. Ideally
the function should be robust enough to handle systems of equations provided by
other modules and should be able to determine the nature of the system and linearize
it appropriately.

In general, a linearized system can be expressed as:

`M*Derivative(q, t, t) + K*Derivative(q, t) + C*q = Q`

where q is a vector containing all the states necessary to describe the system in 
its current configuration, and M, K, C, and Q are the mass, stiffness, damping, and 
forcing matrices. As such, a tuple of  M, K, C, Q, and q will be returned 
from the linearization function:

`M, K, C, Q, q = linearize(expression)`

A kwarg may be added as well to return instead the standard state space form

`Derivative(x, t) = A*x + B*u`

which is used often in control theory. In that case, a tuple of A, B, x, and 
u would be returned:

`A, B, x, u = linearize(expression, state_space=True)`

**2.) Linearization methods**

Currently the `KanesMethod` class has a `linearize` method. This will be refactored
to call out to the general `linearize` function. As the `KanesMethod` object should
have knowledge about the nature of it's constraints and states, additional hints
could be passed to the function. 

A `linearize` method will also be added to the `LagrangesMethod` class.

**3.) Linearized EOM Generation**

A `linearized_eom` method will be added to the `KanesMethod` and `LagrangesMethod`
classes. This will start the linearization process before the EOM are fully solved for.
This will reduce computation time due to the simpler equations, and should result in 
similar equations to linearizing the fully solved nonlinear EOM.

*Note that the previously described interface is only a rough model, and will most likely
change as problems are encountered. The basic functionality though should remain consistent
with the above description.*

If time permits, the following will also be implemented:

**1.) Improved Code Generation for Linear Systems**

    One potential use of the linearization functionality would be to solve for a linearized system of
    equations about a general equilibrium point, and then generate code to run simulations based off of
    that. For this system to work, the `sympy.utilities.codegen` or `pydy-code-gen` module will need 
    to be improved to better handle the matrix operations used in calculations for linear systems.

**2.) Improve EOM Efficiency of Symbolic Derivation**

    As discussed in [this example](http://nbviewer.ipython.org/github/jcrist/pydy_examples/blob/master/differential_drive/Differential%20Drive.ipynb), the derivation of EOM can be time consuming, and often
    rather lengthy expressions. Possible speed improvements can come from fixes to the differentiation
    routines, as well as the simplification routines. Further, changes in the derivation algorithm may
    allow for equation simplification along the way, resulting in a simpler final output.

## Timeline

Below is a proposed timeline for this project.

### Community Bonding Period

Familiarize myself with Kane's Method for solving multibody dynamic systems. This
was never taught during my graduate multibody dynamics course, as most work focused 
on Lagrange's Method and Hamiltonian Mechanics.

Read through the current methods for generating EOM in using both Kanes and Lagranges
methods. This will be beneficial later on when implementing the `linearized_eom`
methods.

### Week 1-2

Develop a set of benchmark tests of nonlinear and linearized EOM. These will be
used to validate the code produced. Possible benchmarks include a Rolling Disk
with dependent velocities and coordinates, as well as the Whipple Bicycle Model [2].


### Week 3

Refactor the current `KanesMethod.linearize` code into a separate function.
Simplify the control flow of the function to reduce complexity, and pull common
bits into separate functions/helper functions.

Validate the refactored `linearize` code using the benchmark tests.

A pull request can then be sent in to use this refactored code. The benefit of
this method is that as more system cases are added, additional PRs can be sent,
avoiding a "code-dump" at the end of the semester.

### Week 4

Research general linearization methods (some work has been done on this already,
the methods proposed in [1], [3] and [4] look promising). Plan out the interface and 
control flow for `linearize`.

### Week 5-6

Implement unconstrained, holonomic, and non-holonomic constraint linearization
procedures. Test using EOM generated by Lagranges and Kanes method using the
benchmarks.

### Midterm Evaluation

### Week 7

Finish up the work from weeks 5 and 6 (if any). Implement class methods in 
`KanesMethod` and `LagrangesMethod` for linearization, calling out to the 
`linearize` function with hints. Develop tests and examples for documentation.

### Week 8-10

Add a method to `KanesMethod` and 'LagrangesMethod' that linearizes the equations 
before solving for the EOM. This should result in a faster solution time, as 
well as similiar results to the "post-linearization" approach. Methods for accomplishing
this are discussed in detail in [5] (Kane's Method), and [6] (Lagrange's Method).
The results will be tested for accuracy with the benchmarks.

### Week 11-12

Improve algorithm speed and quality. Solving for the EOM of complicated systems currently
can take some time. A "pre-linearized" approach should speed this up considerably.
Possible speed improvements can come from fixes to the differentiation routines,
as well as the simplification routines. 

Ideally the resulting linearized equations would be short and simplified enough 
to be human readable.

### Week 13

Finish adding tests and documentation for the new features. An example showing the workflow,
starting with EOM derivation, and ending with linearization, as well as one doing
pre-linearization for comparison will be added.

## Programming Background

I have been coding in Python for ~4 years. I also have experience in C++, C,
Matlab, and recently Julia. I worked as a Python developer for Seagate for
a summer, developing interfaces to manufacturing and test log tools, as well
as implementing a real-time data analysis application.

As mentioned in my bio, I use the scientific python stack heavily in my research.
A project I am currently developing uses python and a usb microcontroller to 
implement an open-source data acquisition device. Python is used to generate 
the run-time code for the microcontroller (data acquisition routines, controller
calculations, etc...). Data is then streamed from the microcontroller via USB
to the computer, where a python script runs real-time analytics and plots
the data using `pyqtgraph`. The goal is to eventually produce a fairly full-
featured alternative to LABVIEW or Matlab's xPC Target.

I'm just getting started with version control, but am slowly becoming comfortable
with git and the general github workflow.

## Patch requirement

I have submitted several patches to Sympy, and am working on an example
for Pydy/Sympy.physics.mechanics.

**Merged:**

- [PR 2997](https://github.com/sympy/sympy/pull/2997):
  
  This was a fix to issue #[2953](https://github.com/sympy/sympy/issues/2953),
  which dealt with the color printing of vectors and dyadics in the mechanics
  module.

**Waiting Approval:**

- [PR 2987](https://github.com/sympy/sympy/pull/2987):

  Added `use_array` kwarg in `lambdify` to allow conversion into numpy arrays
  instead of matrices

- [PR 7253](https://github.com/sympy/sympy/pull/7253):

  Fixed a bug in `lambdify` so that all symbols are replaced with dummy
  variables before lambdification.

- [PR 7252](https://github.com/sympy/sympy/pull/7252):

  Refactored `KanesMethod._mat_inv_mul` into a separate function, and modified
  the code in `LagrangesMethod.rhs` to use it. This made the two classes consistent
  with each other, providing a more uniform interface.

**In Progress:**

- An [example](https://github.com/jcrist/pydy_examples/tree/master/differential_drive)
  for using Sympy mechanics to solve for the equations of motion of a differential
  drive robot using `LagrangesMethod`. As most examples in the codebase are about
  using `KanesMethod`, I feel this is a valuable contribution.

References
----------
[1] Peterson, Dale, Gilbert Gede, and Mont Hubard. "A linearization procedure for 
    constrained multibody systems." (2014): Manuscript. 

[2] Meijaard, J.P., Papadopoulos, J.M., Ruina, A., Schwab, A.L.: Linearized dynamics equations 
    for the balance and steer of a bicycle: a benchmark and review. Proceedings of the
    Royal Society A: Mathematical, Physical and Engineering Sciences 463(2084), 1955-1982
    (2007) 

[3] Kang, J.S., Bae, S., Lee, J.M., Tak, T.O.: Force Equilibrium Approach
    for Linearization of Constrained Mechanical System Dynamics. Journal
    of Mechanical Design 125(1), 143 (2003). DOI 10.1115/1.1541631. URL
    http://mechanicaldesign.asmedigitalcollection.asme.org/article.aspx?articleid=1447404 

[4] Negrut, D., Ortiz, J.L.: A Practical Approach for the Linearization of the
    Constrained Multibody Dynamics Equations. Journal of Computational
    and Nonlinear Dynamics 1(3), 230 (2006). DOI 10.1115/1.2198876. URL
    http://computationalnonlinear.asmedigitalcollection.asme.org/article.aspx?articleid=1393955

[5] Kane, Thomas, and David Levinson. Dynamics, Theory, and Applications. McGraw-Hill, 1985. Print. 

[6] Baruh, Haim. Analytical Dynamics. McGraw-Hill. 1998. Print.