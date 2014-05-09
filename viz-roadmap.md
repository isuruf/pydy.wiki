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

This is a brief overview of the architecture of the PyDy side which likely has strong similarities to MotionGenesis. Both software packages produce time trajectories of variables as a result of simulation which can be consumed by a visualization application.

## EoM Derivation
The symbolic form of the equations of motion of rigid body systems are deriving using tools in SymPy's `physics` package. In particular the `vector` package and `mechanics` packages, provide an API for defining systems and outputting SymPy symbolic expressions representing the equations of motion of a system.

The inputs to this step are vector, Point, RigidBody, and Particle objects which contain SymPy symbols and functions, the outputs are SymPy expressions for the equations of motion.

## Code Generation (or EoM printing)
On the PyDy side we can generate executable numerical code in a variety of languages using the printing and code generation facilities in SymPy. This give us the ability to generate C, Fortran, Javascript, Python, Theano, etc. The `pydy.codegen` package uses SymPy's basic tools for generating efficient equation of motion evaluators.

The inputs to code generation are SymPy expressions and the outputs are executable code in a variety of languages which can evaluate the equations of motion expressions.

## Integrators
Most efficient ODE integration routines are written in "server side" languages. Projects like ODEpack and Sundials provide highly efficient and optimized integration routines. As far as I know, there is no equivalent on the client side (i.e. Javascript). We typically use various integrators that have Python bindings to do the "server side" integration.

The integrators typically take a function of the right hand side of the ODEs (optional jacobian), initial conditions, system input values, and a time vector, the outputs are the state trajectories and/or various other outputs which can be a function of the states and system inputs. The trajectories can be provided step by step.

## Visualizer
A visualizer can create plots or 3D visualization of the integrator's output either in realtime or after the simulation has been computed. Both are needed because some simulations can't run in real time due to computational costs. A real time integrator can allow real time inputs to the system to be applied. The visualizer consumes the intergrator's output and produces animations of the system's motion.

`pydy.viz` takes descriptions of shapes, reference frames, points, and state trajectories to generate the trajectories of 4 x 4 transformation matrices for objects in a three.js scene. The output is a json data structure containing all info needed to instantiate a three.js scene and animate the objects.

## Client Side Visualizer Desires

The visualization portion of the code base can likely be shared by PyDy and MotionGenesis.

* A modular client side visualizer for animating rigid body systems. The inputs should be the scene's description (3D geometry, colors, textures) and the position/orientation of all bodies in the scene.
* The user interface should provide the ability to:
  * play, start, stop, pause, select a frame.
  * export to a video format.
  * change system constants and initial conditions.
* Scenes should be exportable as self contained HTML/CSS/JS code that can be embedded into or hosted as web sites without the need of server side code.
* It needs to have "hooks" so that we can pass in animation data from the server (or client).