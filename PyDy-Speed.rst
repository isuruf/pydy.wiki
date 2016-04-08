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

- :math:`\sum F`: The sum of all the forces on the system.
- :math:`p`: The linear momentum of the system.
- :math:`t`: Time
- :math:`\sum T`: The sum of all of the forces on the system.
- :math:`H`: The angular momentum of the system.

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

Note that the above is failing with the latest version of Theano. A bug likely
needs to be reported to PyDy, SymPy, or Theano:
https://github.com/pydy/pydy/issues/344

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
it may be useful to inspect the equations of motion in it's analytical form. So
viewing a simplified form of the equations is very helpful.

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
[2]_, i.e. Gaussian Elimination bounds, where n is the rank of the mass matrix and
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
from all methods (Kane, Lagrange, etc) but is elegantly and more simply done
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

Linearization
=============

Linearization of the ordinary differential equations give a simplified view
of the system and a broad set of tools exist to utilize this form to understand
more about the system. For example, this is the most common form for developing
automatic controllers. The equations of motion can be linearized about an
operating point by taking the Taylor series of the equations. In general, this
is simple and requires taking the derivatives of the complex expressions and
substituting the operating point (q, u, r, or maybe even p). But their are
complications if there are non-linear relationships that constrain the q's and
or u's. Then the chain rule has to be carefully used to find the correct
linearization. This is all done automatically by the ``Linearizer`` class in
the mechanics module. For example:

.. code:: ipython

   In [1]: from pydy.models import n_link_pendulum_on_cart

   In [2]: sys = n_link_pendulum_on_cart(10)

   In [3]: %time M, A, B, r = sys.eom_method.linearize(new_method=True)
   CPU times: user 9.99 s, sys: 28 ms, total: 10 s
   Wall time: 10 s

This returns the components of the system such that:

.. math::

   \mathbf{M} \dot{x} = \mathbf{A} x + \mathbf{B} r

where

.. math::

   x = \left[q \\
             u \right]

This linearization process can take a huge amount of time for complex systems.
The linearization of the bicycle example gives a idea of that:

https://github.com/sympy/sympy/blob/master/sympy/physics/mechanics/tests/test_kane3.py

Gradients, Jacobians, and Hessians
==================================

A related operation to linearization is the formation of gradients, Jacobians,
and Hessians to help a variety of numerical solvers improve their performance.
For example, if you have a stiff set of ODEs, you can provide the Jacobian of
the system. For example if you'd like to integrate the equations of motion with
SciPy's ``odeint`` function you can optionally provide :math:`\frac{\partial
\dot{x}}{\partial x}`, which can be computed, naively, using SymPy with:

.. code:: ipython

   In [1]: from pydy.models import n_link_pendulum_on_cart

   In [2]: sys = n_link_pendulum_on_cart(3)

   In [3]: x_dot = sys.eom_method.rhs()

   In [4]: %time jac = x_dot.jacobian(sys.states)
   CPU times: user 2.34 s, sys: 0 ns, total: 2.34 s
   Wall time: 2.33 s

   In [5]: sys = n_link_pendulum_on_cart(4)

   In [6]: x_dot = sys.eom_method.rhs()

   In [7]: %time jac = x_dot.jacobian(sys.states)

   In [9]: from sympy import count_ops

   In [10]: count_ops(x_dot)
   Out[10]: 128286

Note that line [7] doesn't complete for me in 20 minutes. Something is wrong
there. I thought it used to work. The SymPy cache size may need to be set to a
larger than default value for this to complete.

The computational speed of forming the Jacobian is quite excessive when calling
the basic algorithms. The time to compute the Jacobian seems to go up
exponentially wrt to the number of degrees of freedom in the system.

Here is an example of using the Jacobian with ``odeint``:

.. code:: pycon

   >>> from pydy.models import n_link_pendulum_on_cart
   >>> import numpy as np
   >>> from scipy.integrate import odeint
   >>> from sympy import lambdify
   >>> sys = n_link_pendulum_on_cart(2)
   >>> rhs = sys.eom_method.rhs()
   >>> jac = sys.eom_method.rhs().jacobian(sys.states).T
   >>> sys.constants = {k: 1.0 for k in sys.constants_symbols}
   >>> sp = sys.specifieds_symbols.pop()
   >>> f = lambdify(sys.states, rhs.xreplace(sys.constants).xreplace({sp: 0.0}), modules='numpy')
   >>> df = lambdify(sys.states, jac.xreplace(sys.constants).xreplace({sp: 0.0}), modules='numpy')
   >>> eval_derivs = lambda x, t: f(\*x).squeeze()
   >>> eval_jac = lambda x, t: df(\*x)
   >>> y = odeint(eval_derivs, np.ones(6), np.linspace(0, 100, 500), Dfun=eval_jac, col_deriv=True)

Furthermore, optimization problems that involve evaluating the equations of
motion typically require extremely fast evaluation of the gradient of the
objective function, the Jacobian of the equations of motion, and the Hessian of
the two all with respect to the unknown optimization variables (q, u, r, or p)
for use in gradient based optimization algorithms. SymPy has the ability to
compute all of these analytically. Opty is a prototype package that solves
optimal control problems of complex dynamic systems using the direct
collocation optimization method and is all based on the ability of SymPy to
take these analytical derivatives. Opty executes extremely fast for very large
number of optimization variables. See the examples here:

https://github.com/csu-hmc/opty

Numerical Evaluation
====================

For all of these analytical expressions: M, F, x', dM/dx, dF/dx, it is desired
to numerically evaluate the expressions with double precision floating point
numbers as fast as possible. This the evaluation speed for any of these has a
large bearing on the speed of integration, optimization, etc. We currently use
SymPy's code generation tools to convert the expressions into functions in a
variety of languages to obtain fast double precision numerical evaluation.

For any non-trivial system the non-linear equations of motion must be evaluated
numerically. The most common example would be to numerically evaluate M and F.
Both of these are functions of:

- q : a 1d array of floating point generalized coordinate values
- u : a 1d array of floating point generalized speed values
- r : a 1d array of floating point specified exogenous inputs
- p : a 1d array of floating point model constants
- t : a floating point scalar value of time

where:

.. math::

   \dot{u} = M(q, p, t){-1} F(q, u, r, p, t)

M is an n x n matrix where most of the entries are long complicated
expressions. These expressions probably have some patterns that are common to
all systems. F is an n x 1 matrix that contains entries that are long
expressions. These may have some patterns but they are likelier to have any
general transcendental mathematical functions in addition to algebraic and
polynomial elements.

It is worth noting that the p array may not need to be an input to a function
that evaluates M and F in the most general use case, but it typically is needed
to be an input, for example for optimization problems.

Once floating point numerical versions of M and F are obtained, efficient
linear solvers can be used to solve for :math:`\dot{u}"`.

For example you can evaluate the right hand side of the first order form of the
equations of motion using Python and Cython using:

.. code:: ipython

   In [1]: from pydy.models import n_link_pendulum_on_cart

   In [2]: from numpy.random import random

   In [3]: sys = n_link_pendulum_on_cart(10)

   In [4]: rhs = sys.generate_ode_function(generator='lambdify')

   In [5]: x, t, r, p = random(22), 0.0, random(1), random(22)

   In [6]: %timeit rhs(x, 0.0, r, p)
   100 loops, best of 3: 4.95 ms per loop

   In [7]: rhs = sys.generate_ode_function(generator='cython')

   In [8]: %timeit rhs(x, 0.0, r, p)
   1000 loops, best of 3: 611 µs per loop

The ``ODEFunctionGenerator`` classes support evaluating the equations of motion
using three different cases. These allow for more or less efficient execution
speeds. To see the differences in the three the timings and profiling are shown
below.

.. code:: python

   import sympy as sm
   from numpy.random import random
   from pydy.models import n_link_pendulum_on_cart
   from pydy.codegen.ode_function_generators import CythonODEFunctionGenerator

   sys = n_link_pendulum_on_cart(5)

   # Case one: M, F form of dynamical equations and pass in the explicit
   # kinematical equations
   M = sys.eom_method.mass_matrix
   F = sys.eom_method.forcing

   g = CythonODEFunctionGenerator(F, sys.coordinates, sys.speeds,
                                 sys.constants_symbols,  mass_matrix=M,
                                 coordinate_derivatives=sm.Matrix(sys.speeds),
                                 specifieds=sys.specifieds_symbols,
                                 constants_arg_type='array',
                                 specifieds_arg_type='array')
   f = g.generate()

   # Case two: solve the full first order state equations
   M_star = sys.eom_method.mass_matrix_full
   F_star = sys.eom_method.forcing_full

   g_star = CythonODEFunctionGenerator(F_star, sys.coordinates, sys.speeds,
                                       sys.constants_symbols, mass_matrix=M_star,
                                       specifieds=sys.specifieds_symbols,
                                       constants_arg_type='array',
                                       specifieds_arg_type='array')
   f_star = g_star.generate()

   # Case three: Solve for x' symbolically and then pass in.
   rhs = sys.eom_method.rhs()

   g_star_star = CythonODEFunctionGenerator(rhs, sys.coordinates, sys.speeds,
                                          sys.constants_symbols,
                                          specifieds=sys.specifieds_symbols,
                                          constants_arg_type='array',
                                          specifieds_arg_type='array')
   f_star_star = g_star_star.generate()

   x = random(len(sys.states))
   t = 0.0
   r = random(1)
   p = random(len(sys.constants_symbols))

.. code::

   In [2]: %timeit f(x, t, r, p)
   The slowest run took 16.94 times longer than the fastest. This could mean that an intermediate result is being cached.
   10000 loops, best of 3: 28 µs per loop

   In [3]: %timeit f_star(x, t, r, p)
   10000 loops, best of 3: 28.7 µs per loop

   In [4]: %timeit f_star_star(x, t, r, p)
   The slowest run took 5.20 times longer than the fastest. This could mean that an intermediate result is being cached.
   100000 loops, best of 3: 4.26 µs per loop

Here it is interesting that the symbolic rhs evaluates signficantly faster than
the ones that solve for x'. I'm not sure why. Also for this small degree of
freedom problem there is not really much difference in case 1 and 2. This is
likely due to the linear solve dominating the calculation.

The profiles show this:

.. code:: ipython

   In [5]: %prun for n in range(10000): f(x, t, r, p)

         350003 function calls in 0.415 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
    10000    0.125    0.000    0.270    0.000 linalg.py:296(solve)
    10000    0.051    0.000    0.051    0.000 {pydy_codegen_0.eval}
    10000    0.048    0.000    0.373    0.000 ode_function_generators.py:723(base_rhs)
    10000    0.028    0.000    0.050    0.000 linalg.py:139(_commonType)
    10000    0.018    0.000    0.018    0.000 {method 'astype' of 'numpy.ndarray' objects}
        1    0.017    0.017    0.415    0.415 <string>:1(<module>)
    20000    0.017    0.000    0.037    0.000 linalg.py:106(_makearray)
    10000    0.016    0.000    0.398    0.000 ode_function_generators.py:606(rhs)
    20000    0.013    0.000    0.017    0.000 numeric.py:406(asarray)
    10000    0.011    0.000    0.017    0.000 linalg.py:209(_assertNdSquareness)
    30000    0.010    0.000    0.013    0.000 linalg.py:111(isComplexType)
    10000    0.009    0.000    0.010    0.000 linalg.py:198(_assertRankAtLeast2)
    10000    0.008    0.000    0.008    0.000 ode_function_generators.py:528(slice_x)
    20000    0.008    0.000    0.011    0.000 linalg.py:124(_realType)
    10000    0.007    0.000    0.007    0.000 linalg.py:101(get_linalg_error_extobj)
    50000    0.006    0.000    0.006    0.000 {built-in method builtins.issubclass}
    10000    0.005    0.000    0.056    0.000 ode_function_generators.py:789(<lambda>)
    10000    0.004    0.000    0.004    0.000 {built-in method builtins.max}
    20000    0.004    0.000    0.004    0.000 {built-in method numpy.core.multiarray.array}
    20000    0.003    0.000    0.003    0.000 {built-in method builtins.getattr}
    20000    0.003    0.000    0.003    0.000 {method 'get' of 'dict' objects}
    10000    0.002    0.000    0.002    0.000 {built-in method builtins.min}
    10000    0.002    0.000    0.002    0.000 {method '__array_prepare__' of 'numpy.ndarray' objects}
    10000    0.001    0.000    0.001    0.000 {built-in method builtins.len}

Note that solving the 5 x 5 linear system takes about 5.2 times longer than
evaluating M and F with ``pydy_codegen_0.eval``. Note that the difference in
tottime and cumtime for numpy.linalg.solve is time spent in the Fortran
routine, so the numpy overhead is about half the computation time for this
problem. It would be nice to call Lapack's solvers directly in the generated C
code. This could also be sped up using scipy.linalg.solve and setting the flags
to avoid some of the array creation.

 .. code:: ipython

   In [6] : %prun for n in range(10000): f_star(x, t, r, p)

         350003 function calls in 0.400 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
    10000    0.148    0.000    0.290    0.000 linalg.py:296(solve)
    10000    0.047    0.000    0.047    0.000 {pydy_codegen_1.eval}
    10000    0.028    0.000    0.049    0.000 linalg.py:139(_commonType)
        1    0.018    0.018    0.400    0.400 <string>:1(<module>)
    10000    0.017    0.000    0.017    0.000 {method 'astype' of 'numpy.ndarray' objects}
    20000    0.017    0.000    0.037    0.000 linalg.py:106(_makearray)
    10000    0.017    0.000    0.382    0.000 ode_function_generators.py:606(rhs)
    10000    0.013    0.000    0.354    0.000 ode_function_generators.py:712(base_rhs)
    20000    0.012    0.000    0.016    0.000 numeric.py:406(asarray)
    10000    0.012    0.000    0.012    0.000 ode_function_generators.py:528(slice_x)
    10000    0.011    0.000    0.017    0.000 linalg.py:209(_assertNdSquareness)
    30000    0.009    0.000    0.013    0.000 linalg.py:111(isComplexType)
    10000    0.008    0.000    0.009    0.000 linalg.py:198(_assertRankAtLeast2)
    20000    0.008    0.000    0.010    0.000 linalg.py:124(_realType)
    10000    0.007    0.000    0.007    0.000 linalg.py:101(get_linalg_error_extobj)
    50000    0.006    0.000    0.006    0.000 {built-in method builtins.issubclass}
    10000    0.004    0.000    0.051    0.000 ode_function_generators.py:789(<lambda>)
    20000    0.004    0.000    0.004    0.000 {built-in method builtins.getattr}
    10000    0.004    0.000    0.004    0.000 {built-in method builtins.max}
    20000    0.004    0.000    0.004    0.000 {built-in method numpy.core.multiarray.array}
    20000    0.003    0.000    0.003    0.000 {method 'get' of 'dict' objects}
    10000    0.002    0.000    0.002    0.000 {built-in method builtins.min}
    10000    0.002    0.000    0.002    0.000 {method '__array_prepare__' of 'numpy.ndarray' objects}
    10000    0.001    0.000    0.001    0.000 {built-in method builtins.len}

For solving the 10 x 10 numerically, we see that the overall speed is similar
to the previous example.

.. code:: ipython

   In [7] : %prun for n in range(10000): f_star_star(x, t, r, p)

         40003 function calls in 0.055 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
    10000    0.025    0.000    0.025    0.000 {pydy_codegen_2.eval}
        1    0.010    0.010    0.055    0.055 <string>:1(<module>)
    10000    0.008    0.000    0.045    0.000 ode_function_generators.py:606(rhs)
    10000    0.008    0.000    0.008    0.000 ode_function_generators.py:528(slice_x)
    10000    0.003    0.000    0.029    0.000 ode_function_generators.py:789(<lambda>)
        1    0.000    0.000    0.055    0.055 {built-in method builtins.exec}
        1    0.000    0.000    0.000    0.000 {method 'disable' of '_lsprof.Profiler' objects}

Finally, we see that the evaluation of the symbolically solved right hand side
is close to 7 times faster than the other methods and that the evaluation of
the right hand side is twice as fast as evaluating M and F. That is odd because
M and F are simpler expressions than M^-1 * F. I would have thought tht
``pydy_codegen_X.eval`` would be faster for the previous example because the
expressions are simpler there.

Now for a larger degree of freedom system, say 20 links you can exposed speed
differences in the first two cases.

.. code:: ipython

   In [2]: %timeit f(x, t, r, p)
   The slowest run took 603.20 times longer than the fastest. This could mean that an intermediate result is being cached.
   10000 loops, best of 3: 48.3 µs per loop

   In [3]: %timeit f_star(x, t, r, p)
   The slowest run took 104.80 times longer than the fastest. This could mean that an intermediate result is being cached.
   10000 loops, best of 3: 62.1 µs per loop

.. code:: ipython

   In [4]: %prun for i in range(10000): f(x, t, r, p)

         350003 function calls in 0.657 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
    10000    0.204    0.000    0.360    0.000 linalg.py:296(solve)
    10000    0.187    0.000    0.187    0.000 {pydy_codegen_0.eval}
    10000    0.059    0.000    0.613    0.000 ode_function_generators.py:723(base_rhs)
    10000    0.030    0.000    0.054    0.000 linalg.py:139(_commonType)
    10000    0.021    0.000    0.021    0.000 {method 'astype' of 'numpy.ndarray' objects}
        1    0.018    0.018    0.657    0.657 <string>:1(<module>)
    10000    0.018    0.000    0.639    0.000 ode_function_generators.py:606(rhs)
    20000    0.017    0.000    0.039    0.000 linalg.py:106(_makearray)
    20000    0.014    0.000    0.018    0.000 numeric.py:406(asarray)
    10000    0.012    0.000    0.018    0.000 linalg.py:209(_assertNdSquareness)
    30000    0.010    0.000    0.014    0.000 linalg.py:111(isComplexType)
    10000    0.009    0.000    0.010    0.000 linalg.py:198(_assertRankAtLeast2)
    10000    0.008    0.000    0.008    0.000 linalg.py:101(get_linalg_error_extobj)
    10000    0.008    0.000    0.008    0.000 ode_function_generators.py:528(slice_x)
    20000    0.008    0.000    0.011    0.000 linalg.py:124(_realType)
    50000    0.007    0.000    0.007    0.000 {built-in method builtins.issubclass}
    10000    0.006    0.000    0.193    0.000 ode_function_generators.py:789(<lambda>)
    10000    0.004    0.000    0.004    0.000 {built-in method builtins.max}
    20000    0.004    0.000    0.004    0.000 {built-in method numpy.core.multiarray.array}
    20000    0.004    0.000    0.004    0.000 {built-in method builtins.getattr}
    20000    0.003    0.000    0.003    0.000 {method 'get' of 'dict' objects}
    10000    0.002    0.000    0.002    0.000 {built-in method builtins.min}
    10000    0.002    0.000    0.002    0.000 {method '__array_prepare__' of 'numpy.ndarray' objects}
    10000    0.001    0.000    0.001    0.000 {built-in method builtins.len}

.. code:: ipython

   In [4]: %prun for i in range(10000): f_star(x, t, r, p)

         350003 function calls in 0.746 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
    10000    0.336    0.000    0.488    0.000 linalg.py:296(solve)
    10000    0.187    0.000    0.187    0.000 {pydy_codegen_1.eval}
    10000    0.029    0.000    0.052    0.000 linalg.py:139(_commonType)
    10000    0.020    0.000    0.020    0.000 {method 'astype' of 'numpy.ndarray' objects}
        1    0.019    0.019    0.746    0.746 <string>:1(<module>)
    10000    0.017    0.000    0.727    0.000 ode_function_generators.py:606(rhs)
    20000    0.017    0.000    0.037    0.000 linalg.py:106(_makearray)
    10000    0.017    0.000    0.698    0.000 ode_function_generators.py:712(base_rhs)
    20000    0.013    0.000    0.017    0.000 numeric.py:406(asarray)
    10000    0.012    0.000    0.012    0.000 ode_function_generators.py:528(slice_x)
    10000    0.011    0.000    0.017    0.000 linalg.py:209(_assertNdSquareness)
    30000    0.010    0.000    0.013    0.000 linalg.py:111(isComplexType)
    10000    0.009    0.000    0.010    0.000 linalg.py:198(_assertRankAtLeast2)
    10000    0.008    0.000    0.008    0.000 linalg.py:101(get_linalg_error_extobj)
    20000    0.008    0.000    0.011    0.000 linalg.py:124(_realType)
    50000    0.006    0.000    0.006    0.000 {built-in method builtins.issubclass}
    10000    0.006    0.000    0.193    0.000 ode_function_generators.py:789(<lambda>)
    10000    0.004    0.000    0.004    0.000 {built-in method builtins.max}
    20000    0.004    0.000    0.004    0.000 {built-in method numpy.core.multiarray.array}
    20000    0.003    0.000    0.003    0.000 {built-in method builtins.getattr}
    20000    0.003    0.000    0.003    0.000 {method 'get' of 'dict' objects}
    10000    0.002    0.000    0.002    0.000 {built-in method builtins.min}
    10000    0.002    0.000    0.002    0.000 {method '__array_prepare__' of 'numpy.ndarray' objects}
    10000    0.001    0.000    0.001    0.000 {built-in method builtins.len}

Here we see that ``numpy.linalg.solve`` is taking 1.3X longer to compute for
the 40 x 40 matrix as compared to the 20 x 20 matrix. But if tottime represents
the numpy overhead to calling Lapack's functions then the 40x40 matrix takes
1.6X longer than for the 20x20. If cumtime-tottime is the time in the Lapack
function then we get 0.122s for the 40x40 and 0.156s for the 20x20, which
doesn't make much sense as it should take longer to solve Ax=b if A is larger.

The above examples all used the defaults from ``numpy.linalg.solve``. SciPy
offers some optimizations for solving a linear system, so a custom solver can
be passed to ``CythonODEFunctionGenerator``:

.. code:: python

   my_solve = lambda a, b: solve(a, b, sym_pos=True, overwrite_a=True,
                                 overwrite_b=True, check_finite=False)

Giving these results for num links = 20:

.. code:: ipython

   In [2]: %timeit f(x, t, r, p)
   The slowest run took 100.34 times longer than the fastest. This could mean that an intermediate result is being cached.
   10000 loops, best of 3: 72.5 µs per loop

   In [3]: %timeit f_star(x, t, r, p)
   The slowest run took 8.39 times longer than the fastest. This could mean that an intermediate result is being cached.
   10000 loops, best of 3: 89.7 µs per loop

   In [4]: %prun -s cumtime for i in range(10000): f(x, t, r, p)

         680003 function calls in 0.965 seconds

   Ordered by: cumulative time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.000    0.000    0.965    0.965 {built-in method builtins.exec}
        1    0.019    0.019    0.965    0.965 <string>:1(<module>)
    10000    0.018    0.000    0.946    0.000 ode_function_generators.py:606(rhs)
    10000    0.044    0.000    0.920    0.000 ode_function_generators.py:723(base_rhs)
    10000    0.015    0.000    0.671    0.000 profile_eom_form.py:7(<lambda>)
    10000    0.162    0.000    0.656    0.000 basic.py:25(solve)
    10000    0.008    0.000    0.360    0.000 lapack.py:405(get_lapack_funcs)
    10000    0.057    0.000    0.352    0.000 blas.py:223(_get_funcs)
    10000    0.039    0.000    0.271    0.000 blas.py:177(find_best_blas_type)
    10000    0.020    0.000    0.220    0.000 numerictypes.py:964(find_common_type)
    10000    0.007    0.000    0.205    0.000 ode_function_generators.py:789(<lambda>)
    10000    0.198    0.000    0.198    0.000 {pydy_codegen_0.eval}
    20000    0.144    0.000    0.190    0.000 numerictypes.py:942(_can_coerce_all)
    20000    0.090    0.000    0.133    0.000 _util.py:141(_asarray_validated)
   140000    0.035    0.000    0.035    0.000 numerictypes.py:951(<listcomp>)
    20000    0.014    0.000    0.018    0.000 numeric.py:406(asarray)
    20000    0.018    0.000    0.018    0.000 {built-in method builtins.getattr}
    20000    0.008    0.000    0.014    0.000 base.py:887(isspmatrix)
   170000    0.011    0.000    0.011    0.000 {built-in method builtins.len}
    50000    0.011    0.000    0.011    0.000 {built-in method builtins.isinstance}
    20000    0.008    0.000    0.011    0.000 core.py:5960(isMaskedArray)
    10000    0.009    0.000    0.009    0.000 numerictypes.py:1015(<listcomp>)
    10000    0.008    0.000    0.008    0.000 ode_function_generators.py:528(slice_x)
    10000    0.005    0.000    0.005    0.000 blas.py:206(<listcomp>)
    20000    0.004    0.000    0.004    0.000 {method 'get' of 'dict' objects}
    20000    0.004    0.000    0.004    0.000 {built-in method numpy.core.multiarray.array}
    10000    0.003    0.000    0.003    0.000 {method 'index' of 'list' objects}
    10000    0.002    0.000    0.002    0.000 {method 'append' of 'list' objects}
    10000    0.002    0.000    0.002    0.000 numerictypes.py:1016(<listcomp>)

   In [5]: %prun -s for i in range(10000): f_star(x, t, r, p)

         680003 function calls in 1.113 seconds

   Ordered by: cumulative time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.000    0.000    1.113    1.113 {built-in method builtins.exec}
        1    0.018    0.018    1.113    1.113 <string>:1(<module>)
    10000    0.017    0.000    1.094    0.000 ode_function_generators.py:606(rhs)
    10000    0.015    0.000    1.064    0.000 ode_function_generators.py:712(base_rhs)
    10000    0.015    0.000    0.845    0.000 profile_eom_form.py:7(<lambda>)
    10000    0.344    0.000    0.830    0.000 basic.py:25(solve)
    10000    0.008    0.000    0.354    0.000 lapack.py:405(get_lapack_funcs)
    10000    0.054    0.000    0.345    0.000 blas.py:223(_get_funcs)
    10000    0.038    0.000    0.267    0.000 blas.py:177(find_best_blas_type)
    10000    0.021    0.000    0.219    0.000 numerictypes.py:964(find_common_type)
    10000    0.006    0.000    0.203    0.000 ode_function_generators.py:789(<lambda>)
    10000    0.197    0.000    0.197    0.000 {pydy_codegen_1.eval}
    20000    0.143    0.000    0.188    0.000 numerictypes.py:942(_can_coerce_all)
    20000    0.090    0.000    0.131    0.000 _util.py:141(_asarray_validated)
   140000    0.035    0.000    0.035    0.000 numerictypes.py:951(<listcomp>)
    20000    0.017    0.000    0.017    0.000 {built-in method builtins.getattr}
    20000    0.013    0.000    0.017    0.000 numeric.py:406(asarray)
    20000    0.008    0.000    0.014    0.000 base.py:887(isspmatrix)
    10000    0.013    0.000    0.013    0.000 ode_function_generators.py:528(slice_x)
   170000    0.011    0.000    0.011    0.000 {built-in method builtins.len}
    50000    0.010    0.000    0.010    0.000 {built-in method builtins.isinstance}
    20000    0.008    0.000    0.010    0.000 core.py:5960(isMaskedArray)
    10000    0.009    0.000    0.009    0.000 numerictypes.py:1015(<listcomp>)
    10000    0.005    0.000    0.005    0.000 blas.py:206(<listcomp>)
    20000    0.004    0.000    0.004    0.000 {method 'get' of 'dict' objects}
    20000    0.004    0.000    0.004    0.000 {built-in method numpy.core.multiarray.array}
    10000    0.003    0.000    0.003    0.000 {method 'index' of 'list' objects}
    10000    0.002    0.000    0.002    0.000 {method 'append' of 'list' objects}
    10000    0.002    0.000    0.002    0.000 numerictypes.py:1016(<listcomp>)

Here the evaluation of ``M``, ``F``, ``M*``, and ``F*`` take about the same
amount of time but the solve for the 20x20 is about 1.3 time faster than the
40x40 solve. Also solve is about 3.3 and 4.2 times slower than the numerical
evaluation of the matrices. But these SciPy flags don't seem to speed up the
linear solver relative to the NumPy version. This needs more investigation.

Code Generation and Pre-optimizations
=====================================

There are many opportunities to use the mathematical information that SymPy
"knows" about any given expression to reorganize and re-express it for optimal
compilation and for evaluation execution speed, the latter typically being the
most important. A simple example would be to use ``x*x`` instead of ``pow(x,
2)`` in C for the SymPy expression ``x**2``, which compilers may or may not do.
Another example of this using common sub-expression elimination as a
pre-compiler optimization (even though most compilers will do some CSE). We can
examine the difference in execution speed of an expression with and without CSE
using GCC here:

.. code:: ipython

   In [1]: from pydy.models import n_link_pendulum_on_cart

   In [2]: from pydy.codegen.cython_code import CythonMatrixGenerator

   In [3]: from numpy.random import random

   In [4]: sys = n_link_pendulum_on_cart(5)

   In [5]: x = sys.states

   In [6]: r = sys.specifieds_symbols

   In [7]: p = sys.constants_symbols

   In [8]: sym_rhs = sys.eom_method.rhs()

   In [9]: %time g = CythonMatrixGenerator([x, r, p], [sym_rhs], cse=False)
   CPU times: user 1min 9s, sys: 28 ms, total: 1min 9s
   Wall time: 1min 9s

   In [10]: %time f = g.compile()
   CPU times: user 12 ms, sys: 12 ms, total: 24 ms
   Wall time: 1min 26s

   In [11]: args = random(12), random(1), random(12), random(12)

   In [12]: %timeit f(*args)
   The slowest run took 25.74 times longer than the fastest. This could mean that an intermediate result is being cached.
   100000 loops, best of 3: 4.7 µs per loop

   In [13]: %time g = CythonMatrixGenerator([x, r, p], [sym_rhs], cse=True)
   CPU times: user 58.2 s, sys: 4 ms, total: 58.2 s
   Wall time: 58.1 s

   In [14]: %time f = g.compile()
   CPU times: user 4 ms, sys: 4 ms, total: 8 ms
   Wall time: 1.64 s

   In [15]: %timeit f(*args)
   The slowest run took 36.93 times longer than the fastest. This could mean that an intermediate result is being cached.
   100000 loops, best of 3: 2 µs per loop

This has some funny timings for the symbolic and compilation work but it is
clear that the pre-cse optization more that doubled the speed of execution in
this case.

Ideas:

- Specific optimizations for types of functions and expressions that are
  common.
- Use pre-CSE (computing CSE needs to be fast) before compiling.
- Break the functions up into chunks for multi-threaded compilation.
- For these large expressions the CSE describes an acyclic graph. These kinds
  of graphs can be parallelized. It may be possible to parallelize the
  execution of these generated functions on multi-core machines for speed
  gains.
