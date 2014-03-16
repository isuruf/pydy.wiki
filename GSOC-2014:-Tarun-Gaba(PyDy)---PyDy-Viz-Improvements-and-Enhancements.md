GSOC 2014: Tarun Gaba(PyDy) - PyDy-Viz Improvements and Enhancements

## AIM: ##

To improve the existing codebase of pydy-viz, and to provide certain recommended feature enhancements.


## Name and contact info: ##

**Name**: Tarun Gaba

**Email**: tarun.gaba7@gmail.com

**IRC**:@tarzzz on FreeNode

**GitHub Handle**: tarzzz

**Blog**: tarzzz-pydy.blogspot.com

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

1. Integration with IPython and support for MGView
 
2. Visualizing all pydy examples, and adding them to pydy wiki(as demonstrations)

3. Javascript based numerical integrator

4. Miscellaneous feature enhancements:
     - Support for blender/CAD objects in the Mesh Shape class.
     - Support to add backgrounds in Scene, to make it more natural.
     - 



###Description of work(by timeline): ###

**Community Bonding Period**: 

    During this time, I would mainly focus on exploring all the available features available in new IPython(2.0)(Through Mailing lists and experimenting with the new version). Since it is in heavy development stage right now. I would also be looking at various numerical integration techniques and other javascript based packages which have a numerical integrator with them.

    Apart from that I would also be interacting with pydy community on what other miscellaneous features they want in the package. I would be dedicating the a few last weeks of my project on the same.

