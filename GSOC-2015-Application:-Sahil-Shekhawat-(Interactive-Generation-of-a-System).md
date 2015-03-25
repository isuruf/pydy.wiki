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
###AiM
Create an interface for PyDy that will allow specifications of "Body and Joints" and "Points and Velocities" simultaneously. User will be able to use whatever way is more natural and it will transform between two.
* Calculating inertial forces from rigid bodies, and
* determining effects of forces on the coordinates, adding constraints etc.<br>

It will work a layer above PyDy and generate SymPy Mechanics code on the fly and thus, the equations of motion., GUI tools will follow this but I might not have sufficient time to finish this in summer.

I have worked on the interface and it will be as follows:
```
|-System
    |- MultiBodySystem
|-State
|-SubSystem
    |- BodySubSystem
    |- DefaultSubSystem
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
Adding support of functions  for "points and velocity" approach will add support for many other systems which can not be defined in Bodies & Links. 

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
Follows is the implementational details of each class.<br>
**Note: API Design is done while keeping implementation of GUI tool in focus.**

#### System and State
There is an abstract class ``System`` and ``MultiBodySystem`` will inherit this class.
System will maintain all things which are supposed to be constant in a system like setting up state variables and handling events.<br>
State on the other hand will maintain mutable things i.e all state information like event triggers, subsystems etc.

#### SubSystems
In implementations, most of the functions defined in system and state are actually implemented in subsystems. Thus, force calculated by a system is just summation of forces in each of its subsystems. It will have interdependencies on other subsystems of the same system.System's object will be passed into its constructor<br>

Usage: ``BodySubSystem(system)``

Other than specific subsystems one can also create a custom one. There is also a default subsystems for a system. It implements default standard things for a system like origin, RootReferenceFrame etc.

- **BodySubSystem** - It will define all bodies in a system.
- **DefaultSubSystem** - Will containt all default functionality for a system.
- **ForceSubSystem** - It will define all sorts of forces.

####Forces
I have also defined some standard forces like gravity and spring forces. User can also create a custom one. This is done for the extremely fast creation of system and GUI tool will include different forces, Thus the API design. These forces can be added to ForceSubSystem.

####Body and BodyJoints
Body class represents the physical properties of a body e.g. mass, It is divided into two parts:

* Particle - A Particle Body.
* RigidBody - A Generic Rigid Bomdy with properties like Center of Mass.

BodyJoints Class combines body's physical bodies with a set of state variables defining how a body is allowed to move. Its systems fundamental body and joint object and will parameterize a system's by constructing a multibody tree which will contain all bodies and its unique internal coordinate joint. It will connect a new body with a joint and a reference frame to an existing body in a system (It also adds the body to the system). It has many subclasses defining some general joints which can be used.

Usage: ``Pin(ConnectToBody, Translate(), BodyToConnect, Translate())``
Second and fourth argument changes location and orientation  of a coordinate frame fixed on each of the bodies.

**Explanation: ** There are two frame, one associated with the Joint and one with the body. Thus, second argument located Parent's Joint's frame w.r.t. parent's body's frame.

* Ball - Three degrees of freedom (DoF) (rotational)
* Cylinder - Two DoF (one translation and on rotational along an axis.
* Free - Unrestricted motion.
* Planar - x,y translation and z rotational.
* Pin - one generalized coordinate and one generalized speed.
* Slider - translation along one axis
* Fixed - No motion at all.
* Translation - Three traslation motions in x,y and z
* Screw - one DoF (one rotational)
* Ground - Default Joint for Ground at the root level.

####Constraints
Base class for all constraint classes. There are a bunch of bulit-in constraints  and A custom constraint. Each constraint is a subclass of base Constraints Class. I guess its clear from their name what type of constraints they add. They can be enabled and disabled too keeping GUI need in focus.

Usage: ``conAcc = ConstantAccleration()``

* ConstantAcceleration
* ConstantSpeed
* ConstantAngle
* ConstantDistance
* InLine
* InPlane
* Custom

####Utils
This is where some of the extra funtionalities like Rotation and Translation will be implemented.
They are passed while creating joints to change the location and orientation of bodies. See above defination fo bodyJoints.

Usage: ``Translate(distance, Vector)``

####Measure
This is something unique, It measures values of different state variables on different bodies. It can also measure physical properties too and also supports adding new measure values using existing state varaibles and properties.<br>
Some examples are measuring velocity or kinectic energy.

###Example
Below is an example of creating a double pendulum. I have build something similar as a demo and you can find it at [PyDy-InGen](https://github.com/sahilshekhawat/pydy-ingen)
```
system  = MultiBodySystem()
body_sub_system = BodySubSystem(system)
force_sub_system = ForceSubSystem(system)
pendulum_body_1 = RigidBody(MassProperties(mass, vector, intertia)
pendulum_body_2 = RigidBody(MassProperties(mass, vector, intertia)
Pin(body_sub_system.ground, Translate(), pendulum_body_1, translate())
Pin(pendulum_body_1, translate(), pendulum_body_2, translate())

#Can be visualised using pydy-viz (keeping it, if time permits)
Visualize(system)
```
## Timeline
### Community Bonding Period
* Keep working on improving the API interfaces
* Work on different use cases which might not be supported and finding solutions for them
* Getting more info on such implementation from other similar softwares.

#### Week 1
Develop tests before implementing any of the classes. Having tests from the beginning will help direct the project in the right direction and checks if implementation so that interface for the GUI never breaks.

#### Week 2
Plan and develop features of ``MultiBodySystem`` Class. Implementing various methods and default configurations of a system.

#### Week 3-4
Develop ``SubSystems`` class and its subclasses. A lot need to be done to decide all the methods and functionalities of subsystems class. Its most important part along with BodyJoints. Figuring out most of the subsystems and implement them e.g. ForceSubSystem class

#### Week 5-6
Developing ``Body`` class and its subclasses ``RigidBody`` and ``Particle``. Planing their functionalities. Different physical properties and perhaps implement some specific bodies too for faster creation of systems using GUI.

Will also have to check using tests that all of these classes are working in sync and can be used from a GUI by checking use cases.

### Midterm Evaluation
Implemented functionalities:
* System and State
* Subsystems and its specific subclasses.
* Bodies and its specific subclasses.

#### Week 7-8
Start working on BodyJoints class and its subclasses. It will take some serious efforts to implement them. Needs to figure out how to implement then, what functionalities of different Joints needs to be added and how it will work.
#### Week 9
Develop Utils including Translate and Rotate. will also figure out more classes which can be useful.
#### Week 10
Working on Measure classes and how to get it working. Also, start working on Force classes and its different specific subclasses. 
#### Week 11
finish Force class implementation and start writing documentation for the Python API implemented.
#### Week 12
Finish writing documentations for all the classes developed and start fixing bugs.
#### Week 12
Fixing bugs and start working on GUI stuff, only basic implementation using iteract.js and adding different bodies, forces, Joints and subsystems.
#### Week 13
Buffer Period, will fix unexpected bugs and test the API extensively.
### Final Evaluation
A robust working Python API with all the functionalities working, proper documentation of using API and working tests.
### After GSoc
As I have mentioned earlier, I will implement GUI for this API if time permits otherwise I will implement it post GSoC. I have been associated with Sympy and SympyGamma for one and a half year now and will be in PyDy community adding more features.
## References
1. Simbody
2. MapleSim
3. Discussions with Chris, Jason and Jim