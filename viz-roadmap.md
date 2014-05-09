This page is created to mark the roadmap for `pydy.viz` sub-module.

1. IPython Integration
    - We should be able to visualize in the output cell of IPython notebooks.
    - UI integrated with IPython should be able to change the simulation parameters using (buttons,sliders etc.), and then rerun the simualations.
2. Generic Visualization Viewer
    - A Generic browser based viewer for dynamic engines(MG, pydy, etc.)
    - The viewer should be able to parse the simulation data independently of the dynamics engine with which the data is generated.
    - we should be able to generate static files in the visualizer so that they can be posted on static websites(pydy gallery etc.)

3. A Gallery for pydy examples
    - add visualization code to all those `pydy.examples`, which support visualization.
    - Add a gallery on the wiki, with automated generation of static files from the `pydy.examples`.
    - Automated doc tests for benchmark problems included in `pydy.examples`.
    - Writing a specification for the workflow involved in writing pydy examples and testing benchmark problems.

4. JS Numerical Integrator
    - In case simulations of complex systems are running real slow(we don't know that yet), such that they are unable to support realtime animations, we can move ahead to create our own javascript integrator, which is possible fast enough for generating numerical data and the data can be rendered in realtime, or nearly realtime.

# Motion View Conversation

## EoM Derivation
The symbolic form of the equations of motion of rigid body systems are deriving using tools in SymPy's `physics` package. In particular the `vector` package and `mechanics` packages, provide an API for defining systems and outputting SymPy symbolic expressions representing the equations of motion of a system.

The inputs to this step are vector, Point, RigidBody, and Particle objects which contain SymPy symbols and functions, the outputs are SymPy expressions for the equations of motion.

## Code Generation (or EoM printing)
On the PyDy side we can generate executable numerical code in a variety of languages using the printing and code generation facilities in SymPy. This give us the ability to generate C, Fortran, Javascript, Python, Theano, etc. The `pydy.codegen` package uses SymPy's basic tools for generating efficient equation of motion evaluators.

The inputs to code generation are SymPy expressions and the outputs are executable code in a variety of languages which can evaluate the equations of motion expressions.

## Integrators
Most efficient ODE integration routines are written in "server side" languages. Projects like ODEPack and Sundials provide highly efficient and optimized integration routines. As far as I know, there is no equivalent 