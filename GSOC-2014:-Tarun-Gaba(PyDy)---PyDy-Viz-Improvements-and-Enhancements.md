GSOC 2014: Tarun Gaba(PyDy) - PyDy-Viz Improvements and Enhancements(Draft)

## AIM: ##

To improve the existing codebase of pydy-viz, and to provide certain recommended feature enhancements.


## Name and contact info: ##

**Name**: Tarun Gaba

**Email**: tarun.gaba7@gmail.com

**IRC**:@tarzzz on FreeNode

**GitHub Handle**: tarzzz

**Blog**: tarun-gaba.blogspot.com

##Brief Overview##

PythonDynamics is developing as an extensive framework for analyzing multibody dynamics systems, utilizing various scientific tools and submodules for creating multibody systems symbolically`sympy.physics.mechanics`, integrating them numerically`pydy-code-gen` and then visualizing them in a browser`pydy-viz`.

`pydy-viz` was developed by me as my GSoC project(2013). PyDy-Viz is currently a simple visualizing app, which takes simulation data from numerical integration of Equations of Motion(EoMs), binds them to shape objects, and render them on a Canvas in web-browser(supporting webGLs).


This project aims to improve the package, and to provide certain enhancements(features) to the existing package.
These enhancements have been chosen, taking into consideration recommendations and ideas from the users of the module.

The main aim of this project is to provide:

1. Integration with some renowned and powerful engines, like IPython and MGView
2. Provide a Javascript based numerical integrator.
3. Extending all pydy examples to include visualizations and animations.
4. Optimizations at various levels of the module.
5. hosting all the examples in the form of a web app on pydy website, so that new and existing users can play around with benchmark examples, without having to download the complete package.

This would be accomplished by adding some relevant modules on both Python side
and javascript side, and making a WSGI compliant robust server(currently the existing server is not powerful enough to meet our demands)

##About the Applicant##

I am currently pursuing my Bachelors in Technology(Part 4), from Metallurgical Engineering at Indian Institute of Technology(BHU), Varanasi. I have been indulged in open source for about two years now.

I had participated in GSoC 2013, in which I had worked on pydy-viz. pydy-viz is a visualization module for PyDy. The project involved use of Python, as well as Javascripts/HTML/css for visualizing dynamics systems in a browser based UI. 

`pydy-viz` is hosted here: https://github.com/pydy/pydy-viz/

## The Project ##

The main parts of the project would include:

 - **Support for IPython notebooks:** Currently, PyDy-Viz has a little support for rendering visualizations in the IPython notebook. With the coming of IPython 2.0 and widget support, the aim is to be able to render the visualizations in the output cell itself, alongwith all the animation options being available in the IPython output cell(in form of widgets).

 - **Enabling visualizations in all pydy examples:** Providing visualizations/animations to all the existing pydy examples.
 These examples would be then ported to pydy website as example demonstrations, as well as ported along with source code. It would help new users to get acquanted with various features offered by the module and its capabilities.Animation demonstrations would be helpful in invoking interest among new users towards package.

 - **Integration with MGView:** MGView is a javascript(WebGL) based powerful visualization package. It is quite fast and powerful compared to current pydy, and has various additional features. MGView integration would be done by writing relevant methods to pydy_viz.Scene class, to output/export simulation and visualization data in a format compatible with MGView, so that It can be rendered in MGView.

 - **Support for mesh/shape objects from other 3D design engines:** It includes the functionality to be able to import mesh and shape objects from 3D design packages like CAD, blender etc.

 - **Javascript based numerical integrator**: A Javascript based numerical integrator would be much faster than the existing integrator we are using(from scipy package). It would also allow to change the parameters of the dynamics system from the GUI and then rerun the simulations, with new parameters.

 - **Some minor but useful enhancements**: as suggested by pydy users, like 
 option for adding backgrounds etc. to scene etc.





###Implementation:###

The project would consist of four parts:

1. Integration with IPython and support for MGView(4 weeks)
 
2. Visualizing all pydy examples, and adding them to pydy wiki(as demonstrations)(2 weeks)

3. Javascript based numerical integrator(4 weeks)

4. Miscellaneous feature enhancements:(2 weeks)
     - Support for blender/CAD objects in the Mesh Shape class.
     - Support to add backgrounds in Scene, to make it more natural.
     - Improved unit-testing framework(both python and javascript), integrated with travis.



###Description of work(by timeline): ###

**Community Bonding Period**: 
During this time, I would mainly focus on exploring all the available features available in new IPython(2.0)(Through Mailing lists and experimenting with the new version). Since it is in heavy development stage right now. I would also be looking at various numerical integration techniques and other javascript based packages which have a numerical integrator with them.

Apart from that I would also be interacting with pydy community on what other miscellaneous features they want in the package. I would be dedicating the a few last weeks of my project on the same.

**Week 1(19/05 - 25/05):**
Writing the features, like CAD/blender support for Shape.mesh class. Option to add background to the scene class.

**Week 2(26/05 - 1/06):**
Start working on Javascript numerical integration module. Developing some basic functions and writing documentation and tests for the same.

**Week 3(2/06 - 8/06):**
Continue with the javascript numerical integration module.

**Week 4(9/06 - 15/06):**
Javascript numerical integration.

**Week 5(16/06 - 22/06):**
Finishing the module. Writing tests and documentation. Cleaning up code for midterm evaluations

**Week 6(23/06 - 29/06):** 
Submitting code for midterm evaluations. Start writing extensions to integrate pydy-viz with MGView.Writing relevant method extensions to Scene class to export the json in MGView compatible format.

**Week 7(30/06 - 6/07):**
Finishing MGView integration, with documentation and tests. Polishibg existing code for midterm evaluations. By Midterm evaluations, javascript numerical integration module, and MGView integration should be in place.


**Week 8(7/07 - 13/07):**
Start with IPython integration. Initially design a UI, alongwith the Javascript widgets which can be added to IPython module.

**Week 9(14/07 - 20/07):**
Complete the UI, start writing python methods, utilizing IPython.core.display methods to render the UI in the output cell.

**Week 10(21/07 - 27/07):**
Finish writing the methods on the python side. Start writing code for integration with Javascript numerical integration module, to allow rerunning of simulations, by changing parameters.

**Week 11(28/07 - 3/08):**
Start writing visualization code for pydy examples. Simultaneously posting them to the pydy website's demonstration page.

**Week 12(4/08 - 10/08)(Soft pencil down):**
Finishing pydy examples, cleaning up code, and finishing documentation.


###Resources and References:###

 - I would be using ... for studying numerical integration techniques.

 - IPython(2.0) official documentation for latest features and enhancements.

 - MGView documentation/code for writing the integration module.