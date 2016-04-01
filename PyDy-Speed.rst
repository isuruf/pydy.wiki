
Step 1: Specify the system
==========================

The first step is to specify the kinematics (positions, velocities,
accelerations of points and orientations, angular velocities, and angular
accelerations of reference frames along with kinematic and velocity
constraints) in terms of 3D vector expressions. Then the modeler specifies the
inertial descriptions of particles and rigid bodies (mass, center of mass,
inertia which are scalars, vectors, and dyadics (tensor) respectively).
Finally, any loads (forces and torques) that act on the particles and rigid
bodies are specified as vectors. All of these quantities can be, and typically
are, functions of time. The kinematic vectors are of similar form across
problems and are governed by the geometry of the problem but the vectors that
specify the loads can have any type of non-linear function, i.e. there are
thousands of models to describe different kinds of loads: friction, collision,
etc.

The above process is a very manual task, with most time spent by the modeler
making decisions about the model and ensuring that things are specified
precisely and correctly. This process is bound by the human's thinking and
reasoning time, not computational time.

SymPy is very good at this step in terms of computation speed. Even for the
most complex problems all of these pieces are typically specified by small
expressions. There are two things that could help speed up this process:

Simplification
   It is helpful for the modeler to inspect the scalar, vector, and dyadic
   quantities in mathematical before and after operations are performed like dot
   products, cross products, summation, etc (all of the methods accessible on
   the sympy.physics.vector.Vector class).
Linear System Solving
   It is useful at this step to solve a linear system (Ax=b) symbolically that
   is formed from the velocity constraint equations. For large sets of velocity
   constraints this could be a speed impediment to the modeling process but it
   isn't a primary speed issue.
Non-linear System Solving
   Problems can also have non-linear kinematic (geometric) constraints. Many
   times these can't be solve analytically to reduce the order of the system,
   but sometimes they can. So it is useful to be able to solve non-linear
   systems of equations reasonably fast in the modeling process.

Step 2: Form the equations of motion
====================================

The next step is to take the system description and to formulate the second
order ordinary differential equations or the second order differential algebraic
equations. The canonical form and method is the Newton-Euler method which
gives:

.. math::

   \sum F = \frac{dp}{dt}

   \sum T = \frac{dH}{dt}

These equations can be formulated from the system specifications by a number of
methods (Lagrangian dynamics, Hamiltonian dynamics, Newton-Euler, Kane's
Method, Featherstone/Jain method, etc). The resulting equations from any method
are mathematically equivalent but each method produces equations that have
differences in mathematical (symbolic) complexity and each method takes a
different amount of symbolic computation time. Today, leading methods used in
dynamical software packages are Kane's Method and the Featherstone/Jain method.
This step involves computing derivatives, solving linear systems of equations,
lots of vector operations, etc.

SymPy supports automated methods for Kane and Lagrangian. For complex systems
of fewer than ~20 bodies this step can take minutes. For very large systems
this can take hours of computation time. This can be seen from the results of::

   $ python pydy/bin/benchmark_pydy_code_gen.py 30 100

The above computes the equations of motion of the classic 2D multi-link
pendulum problem for 1 to 30 links. The first plot shows the time to form the
symbolic equations of motion. The time to form the equations of motions
increases quadratically with time using SymPy's ``KanesMethod`` class. The
speed of this process isn't a huge deal for one of models where step 1 takes
the lion's share of the time. But the speed of this step becomes critical if
you'd like to support specifying the system through a GUI tool (long term goal
of PyDy). The equations of motion would likely have to be regenerated on the
fly for changes in the physical specification of the system in the GUI tool. So
speeding up this will allow for new ways of quickly building models.
Furthermore, there are likely opportunities to parallelize the formulation of
the equations of motion.

Lastly, for systems with a small number of bodies and constraints (< 5 or so)
it may be useful to inspect the equations of motion

Step 3: Put equations in first order form
=========================================

To integrate the equations of motion that are formed in step 2, the modeler
usually must put the equations into first order form because most numeric
integrators require that form [1]_. The equations of motion can always be
rewritten into this form:

.. math::

   \mathbf{M} \dot{u}(t) = F(q(t), u(t), r(t), p, t)

Note that the "mass matrix" M is linear in the acceleration scalar quantities.
Computationally, one must extract the mass matrix and then solve the linear
system for the u' values. This operation is bound computationally by O(n**3),
i.e. Guassian Elimination bounds, where n is the rank of the mass matrix and
equivalent to the number of degrees of freedom of the system. The computation
time can be reduced for most system because the mass matrix is usually positive
definite and Cholesky decomposition can be used.

Solving this linear system can be done symbolically or numerically. There are
issues with solving linear systems symbolically because you can't easily detect
if an entry is zero for pivoting. But it is useful to be able to do this
symbolically for certain systems, especially small ones.

It is also useful to note that the Featherstone/Jain formulation can put the
equations of motion into first order form in O(n) time by using an algorithm
that computes the entries of :math:`\mathbf{M}^{-1} \mathbf{F}` on a body per
body basis. This method can be applied to the symbolic equation formulation
from all methods (Kane, Langrange, etc) but is elegantly and more simply done
by using the full Featherstone/Jain method that uses 6D vectors and high
dimensional operators such as screws to do all of the system specification.
Implementing this algorithm symbolically will guarantee a huge speed up in
numerical execution time of the first order equations for systems with large
numbers of bodies (> 20 or so).

.. [1] Some integrators allow the implicit form.

Numerically Evaluating the Equations of Motion
==============================================

TBA

Code Generation and Pre-optimizations
=====================================

TBA

Linearization
=============

TBA

Gradients, Jacobians, and Hessians
==================================

TBA
