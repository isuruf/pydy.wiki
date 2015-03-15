# Information
* **DUE DATE MARCH 16, 2015**
* [Conference Website](http://scipy2015.scipy.org)
* [Tutorial Submission Instructions](http://scipy2015.scipy.org/ehome/115969/259288/)
* [Financial Aid](http://scipy2015.scipy.org/ehome/115969/259279/?&) We may
  also be able to request help from SymPy's funds. Contact Jason for more info.

# A short bio of the presenter or team members
> containing a description of past experiences as a trainer/teacher/speaker,
> and (ideally) links to videos of these experiences if available.

## Jason K. Moore
Jason is a lead developer with both the PyDy and SymPy projects. He utilizes
both packages to run optimal control algorithms for biomechanical systems, in
particular data driven powered prosthetic designs. He is a strong proponent for
Open Science and has a PhD in Mechanical and Aerospace Engineering from UC
Davis. Jason has given numerous scientific talks, been an undergraduate
lecturer, is a certified Software Carpentry instructor, and lead several
scientific computing workshops including tutorials at PyCon and SciPy in the
past.

## Jim Crist
Jim is a graduate student at the University of Minnesota, studying Mechanical
Engineering. He is a core contributor to both the SymPy and PyDy projects, and
uses these packages in a workflow to do everything from modeling dynamic systems
to testing estimation and control algorithms. Jim has given several talks and
tutorials locally on using Python for scientific applications, and also has
co-taught undergraduate engineering courses.

## Tarun Gaba
Tarun is a graduate from Indian Institute of Technology, Varanasi from Metallurgical Engineering.
He is a core contributor to PyDy, and have been contributing in scientific computing and visualization
related packages like IPython, bokeh etc. Tarun has been a Google Summer of Code student for two consecutive years under PyDy, and also co-tutored at PyCon, Montreal 2014. 

# A list of prerequisite skills expected of attendees
> so that participants can chose level appropriate tutorials.

It is best if the attendees have some background with calculus-based college
level physics. In particular, we will utilize vector calculus and ordinary
differential equations. They should also be familiar with the SciPy Stack, in
particular NumPy, SciPy, SymPy, and IPython.

# A description of the tutorial
> suitable for posting on the SciPy website for attendees to view. It should
> include the target audience, the expected level of knowledge prior to the
> class, and the goals of the class.

In this tutorial, attendees will learn how to derive, simulate, control, and
visualize the motion of a multibody dynamic system with Python tools. These
methods and techniques play an important role in the design and understanding
of robots, vehicles, spacecraft, manufacturing machines, human motion, etc. In
particular, the attendees will develop code to simulate the motion of a human
balancing while standing.

This is an advanced tutorial and domain specific but we have found that a broad
audience enjoys the topic. Attendees should be familiar with the basics of the
SciPy stack, in particular NumPy, SciPy, SymPy, and IPython and have some
familiarity with classical mechanics.

# A more detailed outline of the tutorial content
> including the duration of each part and exercise sessions. Please include a
> description of how you plan to make the tutorial hands-on.

In this tutorial, attendees will learn how to derive, simulate, and visualize
the motion of a multibody dynamic system with Python tools. The tutorial will
demonstrate an advanced symbolic and numeric pipeline for a typical multibody
simulation problem. By the end, the attendees will have developed code to
simulate the uncontrolled and controlled motion of a human balancing while
standing.

We will highlight the derivation of realistic models of motion with the SymPy
Mechanics package. Then we will cover code generation to create fast numerical
functions that can be used to simulate the system. The simulation results will
be plotted and visualized with a 3D WebGL browser based tool. Finally, we will
use packages for optimal control to develop a controller that mimics human
standing and visualize these results.

The tutorial is presented through ten interactive IPython notebooks. Each
notebook covers a step in the workflow to developing and analyzing a dynamical
system. The notebooks and the estimated duration is provided here:

https://github.com/pydy/pydy-tutorial-pycon-2014#notebooks

Each notebook contains explanatory text, figures, graphs, etc. that pair with
the spoken lecture. We also present some of the dynamics materials on the
chalkboard. The notebooks contain exercises that are interspersed between the
materials and examples. We try to follow each 10 minutes of teaching with an
exercise. More exercises are used than when this tutorial was previously given. 
There are both canned and open ended exercises. The length of
the exercises varies 3 minutes to 15 minutes.

# Detailed installation instructions
> for various common Python environments so that attendees can have everything
> ready for participating before heading to SciPy.

Detailed installation instructions are provided in the tutorial materials:

https://github.com/pydy/pydy-tutorial-pycon-2014#installation

# If available
> the tutorial notes, slides, exercise files, and IPython notebooks, even if
> they are preliminary.

The tutorial materials can be previewed here:

[https://github.com/pydy/pydy-tutorial-pycon-2014](https://github.com/pydy/pydy-tutorial-pycon-2014)
