**Please see the demo of this project <br> https://github.com/sahilshekhawat/pydy-ingen**

## Myself

* **Name:** Sahil Shekhawat
* **University:** Indraprastha Institute of Information Technology Delhi, India
* **Email:** sahilshekhawat01@gmail.com
* **GitHub username:** [sahilshekhawat](http://github.com/sahilshekhawat)
* **LinkedIn:** [sahilshekhawat](https://in.linkedin.com/in/sahilshekhawat)

### Bio
I am a sophomore at Indraprastha Institute of Information Technology, Delhi, India pursuing Computer Science and Engineering (CSE) with passion for open source technologies. I want to  contribute back, since I have used a lot of technologies myself during my work. <br>
Have been working with a startup, [Backpack](https://usebackpack.com/about) mainly as an Andoid Developer but have also worked with Ruby on Rails and am also their System Admin. I also had my own startup, [Mapstagram](http://mapstagram.herokuapp.com/)

### Programming Background
I am involved in Sympy community from one and a half year now, have good knowledge of their code-base and I have contributed to **[OpenCadJS](https://github.com/bebbi/OpenJsCad/pull/7)** by shifting their backend from lightgl.js to three.js (OpenCadJS is 3D solid CAD using only Javascript) .

With knowledge and experience with Sympy (Python in general) and three.js I will be able to bring out the deliverables mentioned below within the timeframe.

### Patch Requirement
I have submitted several PRs to Sympy, Sympy Gamma and helped with pydy's new theme.<br>
#### Merged
**Sympy**

- [PR 8898](https://github.com/sympy/sympy/pull/8898):This was to fix issue [#8678](https://github.com/sympy/sympy/issues/8678), which was to fix inconsistent behaviour of ``isBoolean``.

- [PR 7303](https://github.com/sympy/sympy/pull/7303): The issue was that ``count_ops`` was not working with logical operations. Fixed that by creating a binary tree and adding support for logical operations. It fixed issue [#7010](https://github.com/sympy/sympy/issues/7010)

**Sympy Gamma**

- [PR 33](https://github.com/sympy/sympy_gamma/pull/33): Some Frontend UI fixes to Sympy Gamma.

- [PR 39](https://github.com/sympy/sympy_gamma/pull/39):This was to fix issue [#37](https://github.com/sympy/sympy_gamma/issues/37) in Sympy Gamma. This fixed errors in ``satisfiable`` in Gamma.
  
- [PR 47](https://github.com/sympy/sympy_gamma/pull/47):  Fixed browser compatibility issues in Sympy Gamma. Some features were not working with Firefox. 

**pydy.github.io.src**

- [PR 11](https://github.com/pydy/pydy.github.io.src/pull/11)This is to create a custom sphinx theme for pydy.org. Made from scratch was merged in [PR #16](https://github.com/pydy/pydy.github.io.src/pull/16)

- [PR 20](https://github.com/pydy/pydy.github.io.src/pull/20):Some minor fixes to pydy.org's new theme.

#### Awaiting Merge
**Sympy**

- [PR 8897](https://github.com/sympy/sympy/pull/8897): It has fixed [#8687](https://github.com/sympy/sympy/issues/8786), which is to not define ``euler function`` for negative numbers.

**Sympy Gamma**

- [PR 32](https://github.com/sympy/sympy_gamma/pull/32):This is a big PR. It adds support for converting Sympy Gamma's results to Ipython notebook. It works perfectly but there is a search for a better patch, Thus, its still open although it is mergable.

# The Project
## Motivation
PyDy is capable of building complex multibody systems but it requires knowledge of and experience with SymPy and PyDy, and for really complex systems code can become quite big. Having a GUI tool which will let user build systems out of 2D/3D shapes and add constraints will make it more accessible and will increase PyDy
s userbase. **Most importantly, commercial product working model has similar features and there is no open source alternative to this in Python** Which will increase chances of this increased user base contributing back to this project. :) .<br>

## Overview
**AiM: Create an interface for PyDy that will allow specifications of "Body and Joints" and "Points and Velocities", The two different ways to define multibody systems.**
For such GUI tool we need a robust backend API which will work a layer above PyDy and generate SymPy Mechanics code on the fly and thus, the equations of motion. **I intent to create Python API in this project**, GUI tools will follow this but I might not have sufficient time to finish this in summer, Thus, I am only focussing on the API.

I have worked on the interface and it will be as follows:
```
|-System
    |- MultiBodySystem
|-State
|-SubSystem
    |- BodySubSystem
          |- RootReferenceFrame
          |- Origin
    |- ForceSubSystem
|-Force
    |- Gravity
    |- UniformGravity
    |- LinearSpring
    |- GlobalDamper
    |- LinearDamper
    |- ConstantForce
    |- ConstantTroque
    |- MobilizerForce
    |- Custom
|-Body
    |- Particle
    |- RigidBody
         |- PendulumBody (example)
|-BodyJoints
    |- Ball
    |- Cylinder
    |- Free
    |- Pin
    |- Planar
    |- Slider
    |- Fixed
    |- Translation
    |- Screw
    |- Ground
|-Constraints
    |- ConstantAcceleration
    |- ConstantSpeed
    |- ConstantAngle
    |- ConstantDistance
    |- InLine
    |- InPlane
    |- Custom
|-Utils
    |- Rotate
    |- Transform
|-Measure
    |- Velocity
    |- KinecticEnergy
```
Each body will have its own reference Frame which will support functions like ``set_ang_vel``. Bodies will also have options to set velocity and points can also be set relative to some other objects. These functions will add support for many other systems which can not be defined in Bodies & Links. 

## If I get time
If I get time, I will start implementing a JS wrapper around the Python API. It will use [interact.js](interactjs.io) to create all the gestures ("Drag and Drop"). It will include 2D and 3D  workspace which will have options to:

* Drag and Drop basic bodies
* Add or change Kinematic Constraints.
* Apply forces.
* View The generated python code.
* Change Settings which contains default values.
* Run visualize of System using pydy-viz.

GUI will send values of all constraints and interconnection of objects using arrays to the API via  IPython module, mainly its Display capabilities for JavaScripts and HTML, in IPython Notebooks.(similar to the current working of pydy-viz).**Thus, providing user a complete tool to create and visualize a system interactively.**

**If I didn't I get time during summer, I will definitely implement the GUI after GSoC.**

## Implementation

## Timeline
TODO
### Community Bonding Period
### Week 1
### Week 2
### Week 3
### Week 4
### Week 5
### Week 6
### Midterm Evaluation
### Week 7
### Week 8
### Week 9
### Week 10
### Week 11
### Week 12
### Week 13
### Final Evaluation
### After GSoc
## References