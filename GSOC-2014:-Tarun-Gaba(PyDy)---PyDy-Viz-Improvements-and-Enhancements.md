#AIM:#

To provide support for IPython notebooks, improve upon pydy examples (and create an interactive gallery) and write a generic visualizer for dynamic engines.Also, provide certain feature enhancements(suggested by users) for PyDy-Viz.

##Name and Contact Info:##

**Name:** Tarun Gaba

**Email:** tarun.gaba7@gmail.com

**IRC:** tarzzz@freenode.net

**Github Handle:** tarzzz

**Blog:** tarzzz-pydy.blogspot.com

**Skype:** tarun.gaba7

Time Zone: UTC+05:30

**Phone Number:** +91 8808333574

##Brief Overview:##

PyDy(Python Dynamics) is developing as an extensive framework for analyzing multibody dynamics systems, utilizing various scientific tools and submodules for creating multibody systems symbolically`sympy.physics.mechanics`, integrating them numerically `pydy-code-gen` and then visualizing them in a browser`pydy-viz`.

PyDy-Viz is currently a simple visualizing app, which takes simulation data from numerical integration of Equations of Motion(EoMs), binds them to shape objects, and render them on a Canvas in web-browser(supporting webGLs).

The main aim of this project is to improve PyDy-Viz from a simple visualizing application to an advanced analysis tool for dynamics systems. 

This would be accomplished by:
 - Providing support for IPython notebooks using the new IPython2.0 widget functionality. 
 - Improving upon current pydy examples to include visualizations (wherever feasible) and create an interactive gallery for examples, which will be hosted on pydy website (very similar to matplotlib gallery).
 - writing a browser based generic visualizer,  which should be able to run visualizations using simulation data from multiple dynamic engines, including pydy. 
In addition, the project also aims to provide some features and enhancements to the existing PyDy-Viz code.
 
This would be accomplished by adding some relevant modules on both Python side and javascript side.
 
##About the Applicant:##

I am currently pursuing my Bachelors in Technology(Part 4), from Metallurgical Engineering at Indian Institute of Technology(BHU), Varanasi. I have been indulged in open source for about two years now.

I had participated in GSoC 2013, in which I had worked on pydy-viz. pydy-viz is a visualization module for PyDy. The project involved use of Python, as well as Javascripts/HTML/css for visualizing dynamics systems in a browser based UI. 

I have sufficient knowledge of IPython and its kernel structure, to be able to accomplish the deliverables. 
 
`pydy-viz` is hosted here: https://github.com/pydy/pydy-viz

I have also been patched for SymPy, where the symbolic mechanics code of PyDy is currently hosted. Here are the links to the PR:

https://github.com/sympy/sympy/pull/1958

https://github.com/sympy/sympy/pull/1296
 
##Utility:##

 A browser based generic visualizer will be able to generate visualizations from numerical simulation data generated from dynamics engines (including pydy and Motion Genesis) irrespective of whether the data is generated from which engine. It will also be compatible with all platforms (being browser based).

IPython is developing as a powerful package for carrying out Python based research and analysis work. IPython notebooks are preferably used in scientific community now for their analysis and research work. Providing support for IPython, it would be much convenient to use PyDy-Viz and its GUI interface, inside the notebooks itself.

Creating visualizations for all PyDy examples would be helpful for new users to get familiar with the capabilities of the pydy-viz package. It would also provide a demonstration of Python Dynamics, once they are hosted on the pubic website(PyDy).

##Details of the project and Implementation:##

The Project is sub-divided into following parts:


**A browser based generic Visualizer:**

This part will span about four weeks, and It would focus on writing a generic visualizer for dynamics systems. The visualizer should ideally be able to generate visualizations for all dynamics engines, and should be independent of which dynamics engine is used for generating data. The visualizer should also have provision for relevant widgets to allow changing the simulation parameters, send the new(changed) parameters to the dynamics engine(running in the backend) and run visualization for the changed parameters.

**Support for IPython notebooks:**

This part will span about another four weeks. It will be focused on writing a UI compatible with IPython2.0's new Javascript widgets feature. In addition to rendering the visualizations inside the notebook, the new UI should be able to change the system parameters and rerun the simulations using the javascript numerical integration module, and render the new results. A call to `scene.display()` should open an output cell



**Enabling visualizations in all pydy examples:**

It will include extending the code of all pydy examples to visualize the examples, and writing specifications for the workflow of new pydy examples, which should be followed by all benchmark problems in the test suite(so that they can be automated). The visualizations would then be hosted on pydy website for demonstration purposes(in a gallery like fashion). This part will span about 4 weeks.


##Description of work(by timeline):##

**Community Bonding Period:**

During this time, I would mainly focus on exploring all the available features available in new IPython(2.0)(Through Mailing lists and experimenting with the new version). Since it is in heavy development stage right now. I would also be looking for various dynamics engines, to study the output data generated from them.

**Week 1(19/05 - 25/05):** Writing the features, like CAD/blender support for Shape.mesh class. Option to add background to the scene class.

**Week 2(26/05 - 1/06):** Start working on Javascript numerical integration module. Start with implementing Runge Kutta Methods.Developing some basic functions and writing documentation for the same.

**Week 3(2/06 - 8/06):** Finishing Runge Kutta Methods, writing tests for the methods.

Week 4(9/06 - 15/06): Implementing Predictor Corrector Methods. writing documentation for the same.

**Week 5(16/06 - 22/06):** Wrapping up the integration module, extending the `Scene` class for outputting the simulation data in MGView compatible JSON format.

**Week 6(23/06 - 29/06):** Clean up code, writing tests and documentation.Submitting for midterm evaluations. By Midterm evaluations, Javascript numerical integration module and plugin for MGView support should be complete.

**Week 7(30/06 - 6/07):** Start with IPython integration. Initially design a UI, alongwith the Javascript widgets which can be added to IPython module. Writing tests and documentation for the same.
 
**Week 9(14/07 - 20/07):** Finishing the UI, writting wrapper for the same using IPython display methods, for rendering them in the output cell.

**Week 10(21/07 - 27/07):** Integrating the IPython UI plugin with the Javascript integration plugin, to allow rerunning of simulations from IPython notebooks itself, after changing simulation parameters. Writing tests for the same.

**Week 11(28/07 - 3/08):** Start writing extensions for existing pydy examples to allow animations in them. Simultaneously hosting them on the pydy website.

**Week 12(4/08 - 10/08)(Soft pencil down):** Finishing the pydy examples. Cleaning up the code, and writing documentation.


##Resources and References:##

 - "An Introduction to Numerical Analysis", by "Andre Suli and David Meyers" for studying numerical integration techniques. I own a hard copy of the book.

 - "Introductory Methods of Numerical Analysis", by "S.S. Sastry" for Numerical Integration techniques. I have a soft copy of the book.

 - IPython(2.0) official documentation for latest features and enhancements.

 - MGView documentation/code for writing the integration module.





 


 
