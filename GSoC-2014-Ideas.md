====Efficient EoM Generation====

Difficulty: Medium to Hard \\
Projects: SymPy \\
Languages: Python, C++

Currently we have basic equation of motion generation with automated Kane's and Lagrange's methods. The algorithm's that derive these equations of motion can be improved in both speed of computation and the resulting simplification of the equations of motion. This project would involve cleaning up the code base, profiling to find the slow functions, and digging into the SymPy codebase for trigsimpification and other relevant function calls to speed up the EoM generation. One could also look into csympy (see below) for speed increases. These modification will help speed up both the entire SymPy codebase and the Mechanics package.

====CSymPy====

Difficulty: Medium to Hard \\
Projects: SymPy \\
Languages: C++, Python

Recently, a C++ implementation of the SymPy core has matured. This library could significantly increase the speed of derviation of the equations of motion of complex systems. This project would be dedicated to ensuring CSymPy worked with all operations typically used in multibody systems analysis. Most work would be done on CSymPy to improve core algorithms such as differentiation and simplification speeds. Large benchmark multibody problems would be developed in Python to test the speed.

====Linearization====

Difficulty: Medium \\
Projects: SymPy \\
Languages: Python

Currently, only the KanesMethod class has a linearization method. We'd like to implement standalone classes for symbolic linearization of generic equations of motion with constraints using the methods in "A linearization procedure for constrained multibody systems" by Peterson, Gede, and Hubbard.

====Wrap Simbody====

Difficulty: Medium to Hard\\
Projects: PyDy \\
Languages: Cython, C++, Python

Simbody is a mutlibody dynamics engine written in C++. We'd like to provide wrappers and integration into the PyDy code base to take advantage of Simbody's Featherstone based numerical approach to multibody dynamics.

====Efficient Code Generation===

Difficulty: Medium to Hard \\
Projects: PyDy, SymPy \\
Languages: Python, C, C++, Fortran, Octave/Matlab

Currently, SymPy Mechanics can derive the symbolic equations of motion of complex mutlibody systems. These continuous differential equations can be solved to find the state trajectories through time. But in only the simplest systems can these differential equations be integrated symbolically. In general, one must integrate the differential equations numerically using various integration routines. For example, SciPy provides functionality for integrating ordinary differential equations as do many other software packages. A classic approach to problems such as these is to automatically generate code that can be integrated using robust numerical routines. We'd like to develop code output classes to interface with KanesMethod and LagrangesMethod classes that utilize SymPy code generation package. Generated code should be able to be directly run and/or compiled and run to perform a numerical integration of the equations of motion and produce time history of states. Besides developing the code generation classes for the KanesMethod and LagrangesMethod results, we'd like to spend some time improving the general code generation portions of SymPy and the common subexpression elimination routines. We'd also like to look into utilizing or learning from other code bases that generate effcient code, such as Theano, numba, parakeet, etc. Some experimental work has been done in the pydy-code-gen package. Thie paper http://jnaiam.org/new/uploads/files/16985fffb53018456cf3506db1c5e42b.pdf could help improve ODE code generation.

Difficulty: Medium \\
Projects: PyDy, SciPy or other projects with numerical integration routines

Another approach to solving ordinary differential equations would be to implement a Mathematica-like NDSovle and InterpolatingFunction classes for numerically solving differential equations. This is different than the code output classes, in that all of the numerics are done at runtime instead of generating separate external code. NDSolve would likely be external to SymPy due to its numerical rather than symbolic nature, but would need to be discussed with the SymPy devs to determine the best location.

====Visualization of System Motion====

Difficulty: Medium \\
Projects: PyDy
Languages: Javascript, Python

We have a basic 3D visualization package that works with sympy.physics.vector and sympy.physics.mechanics objects: http://github.com/pydy/pydy-viz. This package implements Visualization frames that map shapes to reference frames and points. The animated shapes are rendered with three.js in a modern web browser. We'd like to improve this package in a number of ways:

  * Improve the UI design.
  * Possibly integrate the client side with MGView.
  * Display the UI in an IPython notebook cell.
  * Make use of the new IPython widgets to interactively change the simulation parameters during or between simulations. Run simulations from the UI.
  * Provide interactive methods in the GUI to connect shapes to reference frames and points.
  * Support imports of arbitrary meshes and STL models. 

====Physics Abstraction Layer====

Difficulty: Hard\\
Projects: PyDy, OSRF

There are a variety of open source physics and multibody engines available. We'd like PyDy to provide a "physics abstraction layer" to some of the best ones (Simbody, PyDy, DART, MBDyn, Open Dynamics Engine, Bullet, etc) for the Python programming language. This would involve developing a specification for multibody system definition and shim between this specification and at least one or two engines (see http://gazebosim.org/sdf/dev.html for an example). This system would allow plugins to different systems to be created (possible even for commericial packages), then one could manipulate the engines with a common pythonic interface.

====Interactive Generation of a System====

Difficulty: Hard \\
Projects: SymPy and other 2D/3D visualization interactive toolkits
  
Develop GUI based tool for creating multi-body models. This would include a 2D and/or 3D drag-n-drop workspace where you can add in basic bodies, add kinematic constraints, and apply forces. This interactive work would generate SymPy Mechanics code on the fly and thus the equations of motion. If the code output or NDSolve functionality is available, the visualization could even be animated in the same interactive workspace. The commerical product Working Model has features similar to this.

====Flexilbe Body Support====

Difficulty: Hard \\
Projects: SymPy

SymPy Mechanics currently only deals with rigid bodies. It is possible to extend the code base to include the functionality for deriving the equations of motion of systems that include flexible bodies. Flexible bodies can be described by both spatial and time varying partial differential equations. One approach that would integrate well with the KanesMethod class is described in "Dynamics of an Arbitrary Flexible Body
in Large Rotation and Translation" by Arun K. Banerjee and John M. Dickenst, but there are many other algorithms that could be introduced. This project would lie primarily in SymPy by extending the classes in mechanics to handle the spatial variables and including the automatic derivation of the flexible equations of motion.
 
====Benchmark Suite and Robust Testing====

Difficulty: Easy \\
Projects: SymPy, PyDy

Our testing suite currently implements several benchmark problems that have well known solutions in the literature. We like to restructure the tests so that both Kane's method and Lagrange's method (and any future methods) will test the same set of benchmark dynamics problems. We'd also like to make it very easy to add benchmark problems to the test suite (in particular non-trivial cases) so that the current EoM methods and any future methods will automatically be tested against these problems.

====Implementation of Vector Calculus in sympy.physics.vector====

Difficulty: Hard \\
Projects: SymPy, PyDy

Currently, the vector submodule in sympy.physics is focused mainly on mechanics functionality, with bare-bone capabilities for handling vector and scalar fields. We need to beef it up to support advanced vector calculus, especially vectorial integration(time and/or space dependent). To get inspiration, have a look at Prasoon's proposal here- 
https://github.com/sympy/sympy/wiki/GSoC-2013-Application-Prasoon-Shukla%3A-Vector-Calculus-Module. 
A related idea is to extend his work during last GSoC and create a vector module that's based on SymPy's core, and then modify PyDy's inner framework to work with it.

====Random====

Difficulty: Variable \\
Projects: Variable

  * Integrate our system with other popular physics engines such as MBDyn, Bullet, ODE, DART, Simbody, etc.
  * Also see ideas from last year [[gsoc_2013_ideas]] and the [[roadmap]] for more inspiration.
