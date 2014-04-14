The following are some notes and such to layout a framework of what the PyDy code gen tool should do.

# Introduction

In general, multibody systems with only rigid bodies generate 1st order implicit ordinary differential equations of the form:

M(x, t) x' - F(x, u, t) = 0

or in an explicit 1st order form:

x' - G(x, u, t) = 0 

Most numerical ODE integrators require the equations to be in first order explicit form.

x is a vector of generalized coordinates and speeds. This equation, explicit or implicit, is made up of two coupled set of equations, the dynamic equations in which the terms in the M matrix are linear in the linear and/or angular accelerations and the kinematic equations in which the terms in the M matrix are linear in the linear or angular speeds. To get the explicit form needed for the ODE integration routines, one may have to invert M and multiply by F to get G. This inversion is typically done by Gaussian Elimination and has arithmetic complexity of O(n^3) (http://en.wikipedia.org/wiki/Gaussian_elimination#Computational_efficiency). 

We are also interested in computing some outputs, y, at each time step which is a function of the state trajectories, the deterministic input, and time:

y = H(x, u, t)

# Computational Steps

Steps to get to numerical solution of the state trajectories over time given some initial conditions and specified values from a symbolic derivation. The user may want all of these steps automated, or may want only some of it automated. We'd like to keep these steps modular and allow each step to dispatch to different methods.

1. Define the problem (coordinates, bodies, constraints).
2. Derivation (CAS or pen and paper) of symbolic equations with a variety of
   methods (Newton-Euler, Lagrange, Kane, ...). This means computing either M
   and F or G in addition to H. Computing G ultimately requires Gaussian
   Elimination, but Cholesky Decomposition can be used for most problems. This
   can be done numerically or symbolically, the advantages being problem
   dependent.
3. Optional use of common sub expressions in the symbolic expressions. For
   example, if you have to evaluate the cosine of a coordinate 5000 times to
   compute G, it should only be done once by the computer and the same value
   used in all occurrences of the equations of motion. There are general
   routines for finding these common sub expressions and there are routines
   that are tailored to specific types of ODEs, in particular there are common
   patterns that appear in multibody dynamics problems that can be exploited.
   It is worth noting that modern compilers that generate machine code identify
   common sub expressions, so it may not gain you anything if you use cse's
   when generating low level code with a good compiler and the optimal compiler
   flags.
4.  Option 1: You found a symbolic expression for G.
    Generate a numerical routine which can evaluate G given the current state,
    x, current time, t, and any specified values, u. This routine takes
    numerical values of the current state and outputs their derivatives.
    Something like:

    state_derivatives = evaluate_explicit_form(constants, states, specified, time)
    outputs = evaluate_outputs(states, specified, time)

    Option 2: You have symbolic expressions for M and F.

    Generate a numerical routine which can evaluate M and F and numerically
    solve for G given the current state, x, current time, t, and any specified
    values, u.

    M, F = evaluate_implicit_form(constants, states, specified, time)
    state_derivatives = gaussian_elimination(M, F, cholesky=True/False)
    outputs = evaluate_outputs(states, specified, time)
5. Numerically integrate the ODEs given some initial conditions and the deterministic specified input. 

# Addition comments
- We need to be able to specify zero detection, i.e. stop the integration if an output or outputs cross zero.
- What do we do about differential algebraic equations??

# Generating code to be run externally

Some folks just want the M, F, H, or G expressions in some particular language (with or without cse). This would either be expressions they can use in custom code or a function that they can use in their code.

In C a function to evaluate M and F could look like:

```c
void evaluate_implicit(double constants[4], // constants = [m, k, c, g]
                       double coordinates[1], // generalized_coordinates = [x]
                       double speeds[1], // generalized_speeds = [v]
                       double specified[1], // external = [F]
                       double M[2][2], // computed
                       double F[2]) // computed
{
    M[0][0] = 1;
    M[0][1] = 0;
    M[1][0] = 0;
    M[1][1] = constants[0];

    F[0] = speeds[0];
    F[1] = -constants[2]*speeds[0] + constants[3]*constants[0] - constants[1]*coordinates[0] + specified[0];
}
```
For python we'd output something like:

```python
def evaluate_implicit(constants, coordinates, speeds, specified):
    """Returns the mass matrix and forcing vector of the implicit form of the system's ODEs.

    Parameters
    ----------
    constants : list of floats, len(4)
        [m, c, k, g]
    coordinates : list of floats, len(1)
        [x]
    speeds : list of floats, len(1)
        [v]
    specified : list of floats, len(1)
        [f]

    Returns
    -------
    M : list of lists of floats, len(2)
    F : list of floats, len(2)

    """
    M = []
    M.append([constants[1], constants[0]])
    M.append([0, constants[0]])
    F = []
    F.append(speeds[0])
    F.append(-constants[2] * speeds[0] + constants[3] * constants[0] - constants[1] * coordinates[0] + specified[0])
    return M, F
```

If using NumPy, then:

```python
def evaluate_implicit(constants, coordinates, speeds, specified):
    """Returns the mass matrix and forcing vector of the implicit form of the system's ODEs.

    Parameters
    ----------
    constants : array_like, shape(4,)
        [m, c, k, g]
    coordinates : array_like, shape(1,)
        [x]
    speeds : array_like, shape(1,)
        [v]
    specified : array_like, shape(1,)
        [f]

    Returns
    -------
    M : numpy.matrixlib.defmatrix.matrix, shape(2, 2)
    F : numpy.matrixlib.defmatrix.matrix, shape(2, 1)

    """
    M = numpy.matrix(numpy.zeros((2, 2)))
    M[0, 0] = constants[1]
    M[0, 1] = constants[0]
    M[1, 0] = 0
    M[1, 1] = constants[0]
    F = numpy.matrix(numpy.zeros((2, 1)))
    F[1, 0] = speeds[0]
    F[1, 0] = -constants[2] * speeds[0] + constants[3] * constants[0] - constants[1] * coordinates[0] + specified[0]
    return M, F
```
Evaluating the explicit form of the ODEs with Python and NumPy may look like:

```python
def evaluate_explicit(constants, coordinates, speeds, specified):
    G = numpy.matrix(numpy.zeros((2, 1)))
    G[1, 0] = speeds[0]
    G[1, 0] = 1.0 / constants[0] * (-constants[1] * speeds[0] + constants[0] * constants[3] - constants[2] * coordinates[0] + specified[0])
    return G
```
Potential languages to support for expression output:
- Python
- Python + NumPy
- Numba
- parakeet
- Cython
- Theano
- C
- C++
- Fortran
- Matlab
- Octave
- Scilab
- Julia

Others may want a right hand side function and an output function (this may contain calls to a linear solver appropriate for that code M,F>G).

For Python + NumPy and using the previously defined `evaluate_implicit` function you can solve for G=M^-1 * F and form an equation in the standard form for integration routines in Python:

```python
def evaluate_explicit(constants, coordinates, speeds, specified):
    M, F = evaluate_implicit(constants, coordinates, speeds, specified)
    return np.linalg.solve(M, F)

def state_derivatives(x, t, args):
    sol = evaluate_explicit(args[:4], x[0], x[1], args[4](t))
    return np.matrix(sol)
```
Finally, people may want a function that includes the integration routine, so they can simply pass in the initial conditions and the inputs, which returns the state trajectories and the output trajectories.

With Python + NumPy + SciPy

```python
def integrate(state_derivatives, constants, time_vector, initial_conditions,
              input_function, integration_options):
      state_trajectories = odeint(state_derivatives, initial_conditions,
                                  time_vector, args=(*constants, input_function))
      outputs = evaluate_outputs(state_trajectories, constants)
      return outputs, state_trajectories
```

# Requirements
- Evaluate the implicit form of the ODEs in a variety of languages.
- Evaluate the explicit form of the ODEs in a variety of languages. If there is an implicit form one could evaluate the explicit form in the same language or a different one.
- Generate a function suitable for and particular ODE integration routine in a variety of languages.
- Integrate the ODEs using a variety of languages and solvers.
- We must support interacting with all of these with at least Python.

## Generating code that can be used in Python

# PyDy
PyDy is a python based workflow for multibody dynamics, so we'd like to automatically wrap the code that is generated for any applicable languages (Python, C, C++, Fortan) and provide mechanisms to write, compile, and import the code for use in the same Python script used in  

## SymPy
- printing.ccode and printing.fcode: converts single sympy expression to a valid c or fortran string
- utilities.lambdify: prints a lambda function in python that is immediately useable, can pass in matrices and use different backends: mpmath, numpy, python.math, sympy (evalf?)
- utilities.codegen: uses ccode and fcode to generate a complete compilable function in c or fortran
- utilities.autowrap: uses codegen + cython/f2wrap to generated c or fortran code and wrap it
- printing.theanocode: maps sympy expression trees to theano ones and runs theano code gen onit to give a function you can use in python, can pass in matrices

## Theano
Has expression trees for symbolics. It can generate code for the CPU or GPU automatically that is wrapped for Python use. It also maps linear algebra operations to low level code automatically, like solving linear systems.

## Numba
You can use a simple decorator on Python functions that declare types. This will JIT the code into machine code on first call and you can get C speeds. It seems to work well with loop translation, not sure what else.

## Parakeet
JIT tool for decorating Python functions.


# Python ODE related packages

## SciPy
scipy.integrate.odeint and scipy.integrate.ode wrap classic solvers: LSODA, VODE, CVODE, dopri

## Assimulo
Assimulo wraps Sundials and has several fixed step solvers. It also is part of the OpenModelica project and supports modelica models.

## scikits.ode
Wraps sundials.
http://cage.ugent.be/~bm/progs.html

## PyDsTool
http://www.ni.gsu.edu/~rclewley/PyDSTool/FrontPage.html
Wraps scipy.integrate I think. But has VODE with event detection.
See here for details of integrators: http://www.ni.gsu.edu/~rclewley/PyDSTool/Generators.html

## OpenOpt
http://openopt.org/ODE Wraps the SciPy odeint, but also has something called interalg which has an ODE solver.

## Sloppy Cell
http://sloppycell.sourceforge.net/api/SloppyCell.ReactionNetworks.Dynamics-module.html
Has some integration and event detection.

# Low level open source ODE integration

## Sundials
http://computation.llnl.gov/casc/sundials/main.html
Sundials has the CVODE solver for explicit odes.
Python wrappers:
- Cython based wrapper: https://code.google.com/p/python-sundials/
- http://pysundials.sourceforge.net/
- scikit.odes (http://cage.ugent.be/~bm/progs.html): Cython based wrapper of CVODE and IDA: 
- Assimulo (http://www.jmodelica.org/assimulo): Cython based wrappers of CVODE and IDA
- Cython wrapper of IDA
- List of Sundials python wrappers: http://mail.scipy.org/pipermail/scipy-dev/2012-June/017702.html

## ODEPACK
http://people.sc.fsu.edu/~jburkardt/f77_src/odepack/odepack.html
Python Wrappers:
- scipy.integrate.odeint and scipy.integrate.ode wraps LSODA
- http://web.engr.illinois.edu/~mrgates2/ode/ Allows you to right your ODE function in Python, C or Fortran (eliminating Python overhead).

## NetLib
http://www.netlib.org/ode/
Python Wrappers:
- scipy.integrate.ode wraps VODE and ZVODE

# Putting it all together

The user may want to numerically evaluate a variety of things:
 - The right hand side of the generated ordinary differential equations: M^-1 * f(t)
 - The mass matrix and forcing vector components of the ODEs.
 - The entire EoM expression: Fr + Fr*
 - Any number of output equations or output matrices at a given point in time: random expressions that are functions of the states, constants, and specified, the derivatives of the EoM expressions.

The user can compute the symbolic EoMs in two forms:
- M and f of M * x' = f: "unsolved" parts of the rhs
- M^-1 * f: the "solved" right hand side

The EoMs are made up of the kinematic equations of motion and the dynamics equations of motion. You only need to invert the kinematic equations of motion to get the ODE rhs if these are anything other than q' = u. Solving for the q' and u' from the kinematic equations and the dynamic equations, respectively, can happen independently of each other instead of lumping it all in a big M matrix. Both of these should be solved numerically, but the user may solve them symbolically, so M will be the identity matrix and F the rhs of the ODEs. 

## Three code generator classes

The first class will generate code to evaluate the EoM expressions efficiently in any programming language plus whatever output expressions and matrices you want to. It will use common sub expressions based on all the expressions provided to simplify the generated code. This code will return M, f, and the desired outputs as a function of time, the states and the specified inputs. If there is a python wrapper for the language the code was generated for, then there will be options to autowrap the code so these expressions can be immediately evaluated in Python after generation and/or compilation. Note that if the user provides the full expressions for the rhs of the ODE's then this step will produce equations in the form needed evaluation of the rhs in that language.

The second class will generate code that can numerically solve M * x' = f, i.e. solve(M, f) in a variety of languages. This class will depend on the first class and they must be compaitible. For example, if you generated C code with the first class, then you can select any compatible language for generating the solve, i.e. rhs solve step. You could, for example, select the C language and have C code for evaluating the expression and solving the linear system. If you were to select Python, then it would force the autowrapping in the first class so this is available in python, then use np.linalg.solve for example. This class will also let you set the library and options that you want to use for the solve step. If a library offers multiple solutions, i.e. Guassian elimination and Cholesky Decomposition, then you can specify which one you want to use. You can also choose between lapack, eigen, gsl, for example in C. So there will be language, library, and solver options. Once again if the resulting code can be wrapped for Python, then we will use the appropriate wrappers so this rhs evaluation can be called directly in Python.

The third class will generate code for numerically integrating the equations of motion. It will depend on the first and second class so that it knows about what kind of code was generated. Here you will specifiy a language, a libarry that has integrators, and the integrator that you want to use. This will generate a function in that language than can numerically integrate the equations of motion, ideally having realtime access to the states, constants, and specified inputs so that they can be changed dynamically for interactive systems. Once again, if this code can be wrapped for python those options will be available.

1. ExpressionEvaluatorGenerator: Generates code to evaluate the EoM expressions and the output equations.
2. ODERHSEvaluatorGenerator: Optional, solves M^-1 * f if needed.
3. IntegratorGenerator: Generates code that can numerically integrate the EoMs and compute the output expressions at each time step.

If there is Python wrapping for the language used, then these classes will generate Python classes that can do the desired numerical computations.

Note that steps 1 and 2 will be hard to decouple with Theano as a backend.
