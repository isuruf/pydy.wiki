# PyDy Simulation GUI Improvements

## Aim

The goal of this project will be to add significant improvements and features to the PyDy visualization web app.

## Background

PyDy is an open source Python based software package that allows a user to develop mathematical models that predict the motion of complex multibody systems such as robots, musculoskeletal systems, and spacecraft. First, the user develops a symbolic set of ordinary differential or differential algebraic equations using tools in the SymPy Mechanics package. This model is this used to generate low level code for the evaluation of the equations which are used to simulate the system forward in time. The results of the simulation are then displayed as 3D graphics in an interactive web browser based GUI that leverages the Jupyter widget functionality and WebGL through the three.js library.

## Approach

The team will need to learn about the current software setup and evaluate the web app user interface for improvements. In particular, we are looking to add a robust Javascript testing suite, leverage the pythreejs library as a new backend, come of up with a responsive and mobile supported UI, and add features, such as the ability to import CAD models into the visualizer.

## Skills

Students should either have familiarity with or want to learn about HTML, CSS, Javascript, Python, WebGL, SymPy, PyDy, Juypter, and three.js.  

## Deliverables

The students will be expected to deliver the source code in the form of atomic Github pull requests to the main PyDy repository where each contribution includes unit tests and accompanying documentation. The code will be must be reviewed by the students and/or the PyDy software developers.

## Expected Outcome

The expected outcome is a significantly improved and tested UI that works well in all browsers and Jupyter versions.

# PyDy Website Overhaul and Automated Example Gallery

## Aim

The goal of this project will be to redevelop the PyDy website to be attractive and functional with an automated system of displaying example PyDy problems in a gallery with 3D visualizations, source code, and graphics.

## Background

PyDy is an open source Python based software package that allows a user to develop mathematical models that predict the motion of complex multibody systems such as robots, musculoskeletal systems, and spacecraft. First, the user develops a symbolic set of ordinary differential or differential algebraic equations using tools in the SymPy Mechanics package. This model is this used to generate low level code for the evaluation of the equations which are used to simulate the system forward in time. The results of the simulation are then displayed as 3D graphics in an interactive web browser based GUI that leverages the Jupyter widget functionality and WebGL through the three.js library.

We currently have a small set of example problems that are difficult to see in action. Our website links to the source code for these examples and some Jupyter notebooks, but we'd like to have an automated gallery that displays the input and output of the examples in a gallery on the website.

## Approach

?

## Skills

Students should either have familiarity with or want to learn about HTML, CSS, Javascript, Python, WebGL, SymPy, PyDy, Juypter, Sphinx, and three.js.

## Deliverables

The students will be expected to deliver the source code in the form of atomic Github pull requests to the main PyDy website repository where each contribution includes unit tests and accompanying documentation. The code will be must be reviewed by the students and/or the PyDy software developers. The website will need to be automatically deployed to Github pages.

## Expected Outcomes

An improved website experience for users interested in PyDy that gives users easy access to our example problems without installing and running the software.

# SymPy Singularity Function Package

## Aim

The goal of this project will be to add a package to SymPy which implements mathematical singularity functions along with documentation and a variety of beam bending example problems.

## Background

SymPy is a popular open source computer aided algebra system with over 400 contributors and thousands of users. It is part of the core SciPy stack and is included in many Scientific Python and Linux distributions. SymPy has core mathematics but also a variety of domain specific sub-packages.

EME150A is a mechanical design class at UCD that teaches the use of singularity functions for solving beam bending stress and deflection problems. This is traditionally done by hand calculations and can be very tedious and error prone. This process could be improved greatly by a CAS implementation of the functions and some high level abstractions for constructing beam loading profiles.

## Approach

?

## Skills

Students should either have familiarity with or want to learn about Python, Juypter, Sphinx, and open source collaborative development.

## Deliverables

The students will be expected to deliver the source code in the form of atomic Github pull requests to the main SymPy website repository where each contribution includes unit tests and accompanying documentation. The code will be must be reviewed by the students and/or the SymPy software developers.

## Expected Outcomes

A unit tested and documented sub-package for SymPy singularity functions with an assortment of examples in the documentation.