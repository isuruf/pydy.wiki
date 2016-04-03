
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

An example of vector simplification that takes a super long time:

.. code:: python

   from sympy.abc import a, b, c, d, e, f
   from sympy.physics.mechanics import ReferenceFrame

   A = ReferenceFrame('A')
   B = A.orientnew('B', 'Body', (a, b, c), 'XYZ')
   C = B.orientnew('C', 'Body', (d, e, f), 'ZXZ')
   D = C.orientnew('D', 'Body', (a, b, c), 'YZX')

   v = 10 * D.x + 5 * C.y + 5 * B.z + 7 * D.z
   w = 22 * A.x + 7 * B.x + 8 * C.x + 12 * D.y
   x = v.cross(w)

   x.express(A).simplify()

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

Or simply:

.. code:: ipython

   In [1]: from pydy.models import n_link_pendulum_on_cart

   In [2]: %time sys = n_link_pendulum_on_cart(1)
   CPU times: user 124 ms, sys: 4 ms, total: 128 ms
   Wall time: 135 ms

   In [3]: %time sys = n_link_pendulum_on_cart(5)
   CPU times: user 1.1 s, sys: 4 ms, total: 1.11 s
   Wall time: 1.11 s

   In [4]: %time sys = n_link_pendulum_on_cart(10)
   CPU times: user 7.56 s, sys: 12 ms, total: 7.58 s
   Wall time: 7.57 s

   In [5]: %time sys = n_link_pendulum_on_cart(20)
   CPU times: user 1min 9s, sys: 40 ms, total: 1min 9s
   Wall time: 1min 9s

   In [6]: %time sys = n_link_pendulum_on_cart(30)
   CPU times: user 4min 1s, sys: 132 ms, total: 4min 1s
   Wall time: 4min 1s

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
system for the u' values. This operation is bound computationally by O(n**3)
[2]_, i.e. Guassian Elimination bounds, where n is the rank of the mass matrix and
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

The mass matrix and the right hand side can be obtained from PyDy models:

.. code:: ipython

   In [18]: from pydy.models import n_link_pendulum_on_cart

   In [19]: sys = n_link_pendulum_on_cart(15)

   In [20]: M = sys.eom_method.mass_matrix

   In [21]: F = sys.eom_method.forcing

   In [22]: %time u_dot = M.LUsolve(F)
   CPU times: user 8.98 s, sys: 0 ns, total: 8.98 s
   Wall time: 8.97 s

   In [23]: %time u_dot = M.cholesky_solve(F)
   CPU times: user 1min 28s, sys: 4 ms, total: 1min 28s
   Wall time: 1min 28s

The Cholesky solve O(n*3/3) should be twice as fast as LU decomposition O(2 *
n**3 / 3) [3]_.

.. [1] Some integrators allow the implicit form.
.. [2] https://en.wikipedia.org/wiki/Gaussian_elimination#Computational_efficiency
.. [3] https://en.wikipedia.org/wiki/Cholesky_decomposition#Computation

Numerically Evaluating the Equations of Motion
==============================================

For any non-trivial system the non-linear equations of motion must be evaluated
numerically. The most common example would be to numerically evaluate M and F.
Both of these are functions of:

- q : a 1d array of floating point generalized coordinate values
- u : a 1d array of floating point generalized speed values
- r : a 1d array of floating point specified exogenous inputs
- p : a 1d array of floating point model constants
- t : a floating point scalr value of time

where:

.. math::

   \dot{u} = M(q, p, t){-1} F(q, u, r, p, t)

M is an n x n matrix where most of the entries are long complicated
expressions. These expressions probably have some patterns that are commond to
all systems. F is an n x 1 matrix that contains entries that are long
expressions. These may have some patterns but they are likley to have any
general transcedental mathematical functions in addition to algebraic and
polynomial elements.

It is worth noting that the p array may not need to be an input to a funciton
that evaluates M and F in the most general use case, but it typically is needed
to be an input, for example for optimization problems.

Once floating point numerical versions of M and F are obtained, efficient
linear solvers can be used to find the derivative of u.

Code Generation and Pre-optimizations
=====================================

TBA

Linearization
=============

TBA

Gradients, Jacobians, and Hessians
==================================

TBA
