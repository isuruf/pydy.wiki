## AIM: ##
To write a GUI based plugin for enhancing capabilities of PyDy in creating dynamic systems, using an interactive GUI.

## Name and contact info: ##

**Name**: Tarun Gaba

**Email**: tarun.gaba7@gmail.com

**IRC**:@tarzzz on FreeNode

**GitHub Handle**: tarzzz

**Blog**: tarzzz-pydy.blogspot.com

##Brief Overview##

PythonDynamics is developing as an extensive framework for analyzing multibody dynamics systems, utilizing various scientific tools and submodules for creating multibody systems symbolically`sympy.physics.mechanics`, integrating them numerically`pydy-code-gen` and then visualizing them in a browser`pydy-viz`.
`pydy-viz` was developed by me as my GSoC project(2013).

This project aims to provide enhancement to the existing package. It would allow creating dynamic multibody systems interactively in a browser, define forces on them and then saving them as python objects.

It would facilitate creating dynamic systems in a convenient manner, and less prone to conceptual errors while defining the dynamics systems. User should be able to create systems by dragging/dropping elements on a canvas, which are catched by the javascript code.Upon completion of the system(saving!) the data is sent to backend for creating python objects, which can be used for carrying out further processing on the objects.

##About the Applicant##

I am currently pursuing my Bachelors in Technology(Part 4), from Metallurgical Engineering at Indian Institute of Technology(BHU), Varanasi. I have been indulged in open source for about two years now.

I had participated in GSoC 2013, in which I had worked on pydy-viz. pydy-viz is a visualization module for PyDy. The project involved use of Python, as well as Javascripts/HTML/css for visualizing dynamics systems in a browser based UI. 

`pydy-viz` is hosted here: https://github.com/pydy/pydy-viz/

## The Project ##

###Utility:###

 -  This project would provide assistance to people who do not have a coding background, but are interested in working on dynamics systems for experimental purposes. They can create dynamics systems from an interactive GUI, with lesser concerns on defining various elements(forces and inertias etc.) programmatically.

 - It would be helpful for those who are already familiar with SymPy and PyDy, in a way that it would allow quick bug detection and system fixes and creation. It is less error prone to draw systems through an interactive GUI rather than writing statements for the same.


###Implementation:###

The project would consist of three parts:

1. Creating a robust server for communication between GUI(frontend) and Python backend.

2. Creating the interactive GUI with draggable/droppable elements and a Canvas for creating the systems.

3. Creating a bridge between GUI and python backend, for receiving the input from the GUI and converting them into python objects.

###Description of work(by timeline): ###


