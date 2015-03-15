# Information
* **DUE DATE MARCH 16, 2015**
* [Conference Website](http://scipy2015.scipy.org)
* [Tutorial Submission Instructions](http://scipy2015.scipy.org/ehome/115969/259288/)
* [Financial Aid](http://scipy2015.scipy.org/ehome/115969/259279/?&) We may also be able to request help from SymPy's funds. Contact Jason for more info.

# A short bio of the presenter or team members
> containing a description of past experiences as a trainer/teacher/speaker, and (ideally) links to videos of these experiences if available.

## Jason K. Moore
Jason is a lead developer with both the PyDy and SymPy projects. He utilizes both packages to run optimal control algorithms for biomechanical systems, in particular data driven powered prosthetic designs. He is a strong proponent for Open Science and has a PhD in Mechanical and Aerospace Engineering from UC Davis. Jason has given numerous scientific talks, been an undergraduate lecturer, is a certified Software Carpentry instructor, and lead several scientific computing workshops including tutorials at PyCon and SciPy in the past.

## James Crist
Please fill me in.

## Tarun Gaba
Please fill me in.

# A list of prerequisite skills expected of attendees
> so that participants can chose level appropriate tutorials.

It is best if the attendees have some background with calculus-based college level physics. In particular, we will utilize vector calculus and ordinary differential equations. They should also be familiar with the SciPy Stack, in particular NumPy, SciPy, SymPy, and IPython.

# A description of the tutorial
> suitable for posting on the SciPy website for attendees to view. It should include the target audience, the expected level of knowledge prior to the class, and the goals of the class.

In this tutorial, attendees will learn how to derive, simulate, control, and visualize
the motion of a multibody dynamic system with Python tools. These methods and
techniques play an important role in the design and understanding of robots,
vehicles, spacecraft, manufacturing machines, human motion, etc. In particular, the attendees will
develop code to simulate the motion of a human balancing while standing.

This is an advanced tutorial and domain specific. Attendees should be familiar with the basics of the SciPy stack, in particular NumPy, SciPy, SymPy, and IPython and have some familiarity with classical mechanics.

# A more detailed outline of the tutorial content
> including the duration of each part and exercise sessions. Please include a description of how you plan to make the tutorial hands-on.

In this tutorial, attendees will learn how to derive, simulate, and visualize
the motion of a multibody dynamic system with Python tools. The tutorial will
demonstrate an advanced symbolic and numeric pipeline for a typical multibody
simulation problem. These methods and techniques play an important role in the
design and understanding of robots, vehicles, spacecraft, manufacturing
machines, human motion, etc. At the end, the attendees will have developed code
to simulate the uncontrolled and controlled motion of a human or humanoid
robot.

We will highlight the derivation of realistic models of motion with the SymPy
Mechanics package. We will walk through the derivation of the equations of
motion of a multibody system (i.e. the model or the plant), simulating and
visualizing the free motion of the system, and finally we will add feedback
controllers to control the plants that we derive.

# Detailed installation instructions
> for various common Python environments so that attendees can have everything ready for participating before heading to SciPy.

To run these notebooks the SciPy Stack is required. To obtain the needed
packages, we are recommending users install the Anaconda Scientific Python
Distribution which contains most of the necessary software and eases cross
platform installation.

First, download and install Anaconda for your operating system.

Then in an Anaconda terminal (Anaconda CMD prompt on Windows) upgrade to SymPy
0.7.5 by typing and executing:

pip install --upgrade sympy

Then install PyDy with:

pip install pydy

Note on Web Browser Compatibility If you want to see the 3D visualizations you
must have a WebGL compliant browser. Visit http://get.webgl.org/ to see if you
current browseris up-to-date. If not visit http://caniuse.com/webgl to choose a
suitable browser. If not, you will need to upgrade or install another browser.
Note that Chrome seems to be the only full proof browser for Webgl, but we've
had success with the latest Firefox and IE 11.

# If available
> the tutorial notes, slides, exercise files, and IPython notebooks, even if they are preliminary.

The tutorial materials can be previewed here:

[https://github.com/pydy/pydy-tutorial-pycon-2014](https://github.com/pydy/pydy-tutorial-pycon-2014)