# Personal Details

Name: Sachin Joglekar

Email and Google Code username: srjoglekar246@gmail.com

IRC: srjoglekar246 (occasionally online)

Github: srjoglekar246

# About Me

I am Sachin Joglekar, a third year undergrad at Birla Institute of Technology and Science. I was a GSoC 2013 student for SymPy, and have been working with the community for about 1.5 years now. My major contributions include bug fixes and enhancements to the logic module and then to the sympy.physics.mechanics module.

For the past year, I have been working on enhancing the functionality of the vector framework in the physics package, adding basic vector-field capabilities to it. One of the major changes included bringing out the core one level up into the sympy.physics.vector package.

I have been using Python for a long time now, and due to my project work and open source contributions, I have come to know many of its 'magical' intricacies. I am also quite familiar with Git, and I use Python IDLE on an Ubuntu machine for all my coding tasks.

# Brief Overview

Last year, Prasoon Shukla had done a Google Summer of Code project on writing a vector calculus module for SymPy. I, on my part, had to extend his coordinate system-code to involve motion and functions of time. Prasoon's code still has a lot of work to be done, and it does not support motion. Since Gilbert and I had spent quite a bit of time last GSoC trying to build up on it (we wrote quite a bit of code in that direction), I am quite comfortable with the system and its intricacies. I want take up this project, a logical continuation of our last year's work, to finally help it end up as a 'vector' package in the top-level sympy hierarchy- instead of in the physics package.

I guess we underestimated the amount of work that was to be done last year, but since we now have most of the needed code in fragments, its a matter of interfacing them into one neatly-fitted module (and testing it thoroughly ofcourse). Though there are a few functionalities that still need to be added, the basic stuff is ready. Having such a module as a part of SymPy itself will enable a general user to work with vectors as naturally as any other part of SymPy.

The final part of the project would be to start basing the mechanics code off the new module.

# The Project

### Why this project?

Currently, the only hard-core vector calculus package that exists in SymPy, is the `sympy.physics.vector` submodule. Its development began during Gilbert's GSoC, and was then extended by Luke, Angadh and me over the next two years. This submodule, undoubtedly, has proven its power and flexibility in dealing with a variety of mechanics-related tasks. However, there are a few things that it lacks-

1) _Compatibility with the rest of SymPy_. All of `sympy.physics.vector` neglects the global SymPy constraint of immutability, making it an 'outsider' to the rest of the main project. Hence, it is essential to 'bring it in' into the mainframe, _especially_ for other applications to be able to use a common vector framework throughout SymPy. Having the current core inside `sympy.physics` prevents a user, not acquainted with the physics module, from doing general calculations with vector spaces. 

Compatibility with the SymPy mainframe would also mean easier and more 'natural' (SymPy-style) calculus operations with vectors - making them as natural as the SymPy `Expr`.

2) _Speed_. The main boon of the module, the mutability, is its biggest problem in terms of computational speed. Immutability would make the system a _little_ less flexible, but _faster_ and _stabler_. Having a system that has all 3 is what is needed.

To this end, I decided to take up this project for GSoC 2014. Having a common vector calculus module for all of SymPy would make it a basis for other sub-modules, each extending it and making it stronger as needed. As I mentioned earlier, the aim of this project is to make the concept of vectors as natural to SymPy as an `Expr` or any of its subclasses.

It would also undoubtedly benefit PyDy, bringing their work closer to the rest of SymPy and giving them a sleeker core to work on (Stefan had mentioned last year, that the physics module of SymPy sort of exists as a 'separate entity' - this is a step in the direction  of bridging that gap). 

The proposed module, as can be seen in the **Implementation** section, would support all the current functionality, and some more, especially for field-related calculations. My work on `sympy.physics.vector` over the past year, along with my interaction with Prasoon and his work (and writing some code in that direction for last GSoC), will make it easier for me to get to work and start coding without too much of a delay in understanding the system.  

## Implementation

This is a sketch of how the proposed module would be implemented. Since the basic parts of the stuff described in this section derive from work already done by Prasoon or me (with help from Gilbert and Stefan), the level of ambiguity is likely to be quite less. However, the main challenge would be to bring all these fragments of code together into one package, and make them work with each other seamlessly.

The first focus would be to create a stable vector calculus framework for use by any existing/future vector-dependent module in SymPy. Once the core is ready, I will get to work on basing the `sympy.physics.mechanics` code on this module, in a separate branch.

### I) The Coordinate Systems + Vector framework

This part of the implementation would involve restructuring Prasoon's work, refactoring it wherever needed, to build a good foundation for the vector module to work on. I am not _fully_ familiar with Prasoon's implementations, but am familiar with his API and some parts of his code which Gilbert and I helped him with last summer. The new module would deal with 3D spaces _only_, since implementations of n-dimensional spaces in terms of different coordinate systems and motion aspects is beyond the scope of this project.

His code, produced during last year's GSoC, can be seen at https://github.com/prasoon2211/sympy/blob/vector/sympy/vector.

#### The CoordSys classes

These classes represent coordinate systems in 3-dimensional spaces. At the top of the hierarchy is the `CoordSys` class, which acts as the super-class for all types of coordinate systems implemented by Prasoon - `CoordSysRect` (rectangular systems), `CoordSysSph` (spherical systems) and `CoordSysCyl` (cylindrical systems).

At this juncture, it is essential to describe the difference between a coordinate system and a reference frame - something that Gilbert, Stefan, Prasoon and I debated/discussed for quite some time before Gilbert found the solution. A coordinate system is a mathematical concept that helps one describe points or vectors(directions) in space. A reference frame, on the other hand, is the extension of this concept to involve motion (time-dependent quantities). Coordinate Systems may be rotated/translated with respect to each other, _but_ they are stationary.

All of the aforementioned classes would support the standard methods present in the `ReferenceFrame` class, such as `orientnew`, `locatenew` (for translation), and `dcm`. However, they will _not_ have those methods that require mutability, such as the `orient` method. Every functionality will leave the original instance intact, returning new instances when needed. There will be extra methods to convert between different types of coordinate systems, and to obtain the base scalars/vectors associated wrt the concerned system.

#### The Vector class structure

This subsection gives a high-level description of how the vector framework would be built on top of SymPy's architecture. It does _not_ give the full description of the functioning of the vector classes; it also deviates from Prasoon's implementation at some points. Some parts of this will be clearer to me once I have studied the relevant parts of SymPy's core and Prasoon's work in complete detail.

#### `Vector` class

This denotes the super class for all vectors, and implements all the methods necessary for basic functionality associated with them. Thus, every 'vector' would be an instance of a _subclass_ of this class. The user would never initialize any instance of the `Vector` class or its subclasses. Vectors, like in the current architecture, would be initialized only by the necessary methods/helper functions. Extends the `Expr` class from the SymPy core.

**API**-

a. `cross`, `rcross`, `dot`, `rdot` are self-descriptive, and implement the corresponding vector functionality.

b. The `components()` method returns a dict mapping every `Basevector` to the corresponding measure number (this is implemented by every subclass in its own way- its a part of the API to maintain OOP consistency).

c. All the operational methods- `mul`, `rmul`, `add`, etc. would initialize the corresponding sub-class. The sub-class' `new` method would then take care of the details. For example, the multiplication method would just return `VectorMul(self, other)` (though not necessarily an instance of `VectorMul`). This is in tune with the rest of SymPy's architecture, which just initializes the required subclass of `Expr` for any given operation.

d. `dt` - Returns another time-differentiated Vector, similar to current vector framework.

This class' instances would raise Exceptions for all unsupported operations on them, for example, dividing a vector by a vector.

#### `ZeroVector` class

This represents a special case of `VectorMul` in which the measure number = 0. The `components` method for this one returns an empty dict.

#### `BaseVector` class

This denotes the _basic_ unit of all vector expressions, of the type `N.x`. In Prasoon's implementation, this subclasses `AtomicExpr`.

The `components` method for this one returns itself, mapped to the scalar '1'.

#### `VectorMul` and `VectorAdd` classes

The `VectorMul` class (subclass of `Mul`) denotes any vector of the type 'some_scalar * some_Basevector' (except when the scalar is Zero). A `VectorAdd` (subclass of `Add`) instance corresponds to the sum of any vectors (differences between Vectors would just be also `VectorAdd`s) (Again, exception being evaluation to a `ZeroVector`). 

The `new` method of these classes does all the heavy-duty processing - hence, if you multiply a `Symbol` instance with a `VectorAdd`, a `VectorAdd` is returned instead of a `VectorMul`.

#### Why go for this architecture?

First off, this architecture is natural to the rest of the SymPy core, and would integrate well with it. For example, the current Vector architecture defines a custom `diff` method for differentiation of vectors wrt any given `Symbol`. All such kinks would be ironed out once the `Vector` framework becomes a part of the mainframe itself.

Secondly, the class structure as described above, is needed to ensure seamless calculations and evaluation. To put it plainly, we need VectorMul/VectorAdd for the same reason we need Mul/Add. Much of the calculations will thus be handled by the SymPy core itself - leaving the vector module to do just the vector-specific stuff (like ensuring VectorAdd * scalar returns a VectorAdd).

### II) The MovingRefFrame class

This is an extension of the stationary `CoordSysRect` class to bring in the concept of motion. (The user would still be able to calculate coordinates in other types of systems apart from rectangular ones, with helper functions)

This class would be a merger of the `ReferenceFrame` class with the `Point` class from `sympy.physics.vector`. Unlike a `ReferenceFrame`, a `MovingRefFrame` instance would have translational _as well as_ rotational properties, wrt a parent `MovingRefFrame` (The 'root', or the first instance, will have parentframe=None). The 'origin' associated wrt each `MovingRefFrame` can be thought of as a `Point`, hence avoiding the need for an extra class.

This class was already implemented by me with regular inputs by Gilbert, last summer. The PR can be seen at - https://github.com/sympy/sympy/pull/2187 (It also contains code for some helper functions and a `Particle` class).

**API**-

1. _The initializer_

This would take in as inputs information about the parent frame, and the motion properties in terms of translation and rotation. Both of these can be given as a vectorial function of time, with relevant boundary cases. For example, a user could provide a velocity (as a function of time) and the position vector of the frame wrt the parent at any time 't1'. Using the velocity and the position boundary condition, the translational motion of the frame's origin could be perfectly defined wrt the parent. Similarly, the rotational motion can be set either by giving explicit orientation or by providing a vectorial function of time with relevant boundary conditions. The initializer, as per Gilbert's suggestion, also allows a frame to define it's translational motion wrt _itself_. This would be done by providing a tuple as the relevant parameter instead of a vector (Such a vector will not be possible to generate, since the frame itself hasn't been initialized yet). Internally, this is done by first initializing a temporary 'fixed' frame inside the initializer itself, and then using this frame as a parent to define the actual frame's translational motion.

(The exact API, with the relevant parameters can be seen in the aforementioned PR. It is also to be noted that the first `MovingRefFrame`, with parent `None` will define its own variable for time. All `MovingRefFrame` instances in the resulting frame tree will _share_ this time variable, to maintain consistency. The time parameter can be obtained by `framename.time`)

2. `convert_pos_vector(pos_vector, frame)` - Convert a position vector defined in another frame to this frame

3. Relative motion methods - `pos_vector_in`, `trans_vel_in`, `trans_acc_in`, `ang_vel_in`, `ang_acc_in`, `dcm` (`dcm` would be inherited from `CoordSysRect`).

(Note - Since Prasoon's mainframe wasn't ready by the time I implemented this class last summer, I had hacked the current mechanics core to support the initializer and other methods of `MovingRefFrame`. It had worked, providing the whole setup a proof of concept. The resultant code can be seen in my SymPy fork's 'hackedmechanics' branch.)

### III) Helper functions

The following would be similar in functioning to the corresponding functions implemented in `sympy.physics.vector.functions`. A few of them have been implemented in #2187, others will need to be done afresh.

1. `get_motion_params`

2. `express` - would support different coordinate systems.

3. `time_derivative`

4. `dot`

5. `cross`

6. `outer` - Would return a Dyadic

7. `kinematic_equations`

8. `partial_velocity`

Also included would be some basic vector field functions, as in PR #2922.

4. `curl(field, frame)`

5. `divergence(field, frame)`

6. `gradient(field, frame)`

7. `scalar_potential(field, frame)`

8. `scalar_potential_difference(field, frame, pos_vector1, pos_vector2)`

9. `is_conservative(field)`

10. `is_solenoidal(field)`

11. `laplacian`

### IV) The Dyadic implementation

Dyadics were implemented using the SymPy architecture in PR #2306 (https://github.com/sympy/sympy/pull/2306). The class structure would be similar to `Vector`'s, as can be seen in the PR.

### V) The Particle class

This has been implemented in PR #2187. This class would mimic the entire API of the current Particle class, with one small change - its initializer, instead of taking a Point (which would not exist in the new framework), would take translational motion parameters (wrt a parent frame) similar to the `MovingRefFrame` class.

Internally, every `Particle` instance would have a `MovingRefFrame` instance associated with it, with no rotational motion present (This can be visualized as a reference frame fixed to the particle, moving with it). The origin of the internal frame would denote this particle's position.

### VI) The caching/'world' system

This is a concept that was suggested by Gilbert after going through the first draft of my proposal. The 'managed-world' system (name not finalized yet), would add a level of memoization/caching over the rest of the `sympy.vector` immutable architecture - essentially, a mutable entity to help make the immutable structures work more smoothly with each other.

It would store information about the frame tree (frame-to-frame DCMs, velocities etc) for every tree existing in any given session. The way I see it, every frame with parentframe=None (logically, the root of a frame tree), would create a new 'sub-world' in the 'managed world' framework. As new frames get added to the tree, the managed world would keep storing the relevant information. This would mean an organized way of caching, instead of simple function memoization.

I myself haven't figured out the exact details of this yet, but two things would have to be ensured -

1. The rest of the system would work even if this 'managed world' information were emptied somehow - that would mean same calculations again, but it _should_ work.

2. The framework should store only the relevant parts - neither memory nor processing power should be misused.

I may use the caching work Gilbert has been doing for the SymPy core to help me with building this framework.

# Timeline

This is a rough estimate of the timeline I intend to follow during the GSoC period. I have purposely made it a little pessimistic. This is essentially in light of all the delays that we experienced last year, and to respect the fact that the creation of such a module with SymPy's core as the base will be quite tricky at times. 

### Community Bonding Period

_Objectives_-

Read Prasoon's code thoroughly, draw a basic map of all the classes and their API for the entire module. This would ensure that all the future architectural problems, if possible, would be foreseen early and resolved at the design stage itself.

Study the relevant parts of SymPy's core, play around with it to get comfortable with how things are one internally. Figure out the exact details of the 'managed world' system.

This stage may involve getting in touch with Stefan/Prasoon if needed, to clarify any doubts - or with Aaron, if I can't understand something in the core.

### Week 1-2

_Objectives_-

Restructure/Refactor and debug Prasoon's code. Make sure that the work is neatly arranged into not-very-large files as in `sympy.physics.vector`. Ensure that the `CoordSys` class and its subclasses work well, along with the `Vector` class framework.

### Week 3

_Objectives_-

Test the work done so far thoroughly, write proper test cases (some long tests also), to ensure that every boundary case is also accounted for. Debug whenever needed.

### Week 4-5

_Objectives_-

Interface the `MovingRefFrame` code (along with the helper functions) with the module built till now. Merge the helper functions into the module, ensure all of them run without problems. Write tests.

### Week 6

_Objectives_-

Implement the Dyadic framework, with the Vector framework as a reference. Implement all necessary helper functions also. Add tests.

### MID-TERM EVALUATION

### Week 7

_Objectives_-

1. Implement the 'managed world' caching system. Make sure that this gels well with the rest of the system. Do some tests to ensure that timing improves. In the unfortunate case that this doesn't work that well, use simple memoization.

Week 8

_Objectives_-

1. Add the Particle class, add tests too.
2. Write some heavy, long test cases for the vector module, to make sure everythings working well together.

### Week 9

_Objectives_-

1. Work on the Sphinx documentation for the new module.
2. Start looking at the `mechanics` code, and start planning on how to modify the work to make it run on the new framework.

### Week 10-12

_Objectives_-

Work on the `physics.mechanics` module and ensure it runs on the new module. Debug, with mentor's help, wherever needed. Add appropriate deprecation signs wherever necessary. Decide the fate of the current `sympy.physics.vector` module, if everything's been smooth so far.

(This part is likely to take some time, hence 3 weeks to it)

### Week 13

_Objectives_-

Work on the Sphinx docs for the mechanics module, and change them to reflect the new framework's working.

# Example of working (Prototype)

This is a rough mock-session with the proposed module. Parts of the simulation were done using the aforementioned _hackedmechanics_ branch and code from my current PRs. The API is non-final, so open to suggestions from my mentor and the PyDy/SymPy community.

    # Assume all necessary imports

    >>> F1 = MovingRefFrame('F1')

    # Initialize a new MovingRefFrame whose origin starts from (2, 0, 0) in F1, with velocity F1.x
    # In the API below, since boundary value for time is not provided, it is assumed to be zero.

    >>> F2 = MovingRefFrame('F2', parentframe = F1, trans_vel = F1.x, pos_vector_b = 2*F1.x)

    # Calculate the position vector of F1's origin, in F2, as a function of time

    >>> F1.pos_vect_in(F2)

    (-t - 2)*F1.x

    >>> v1 = F1.x + 5 * F1.y

    >>> v2 = F2.z + F1.x + F1.y

    >>> v2.dot(v1)

    6

    # Calculate the gradient of 3*F1_x**2*F1_z in F1 itself

    >>> gradient(3*F1[0]**2*F1[2], F1)

    6*R_x*R_z*R.x + 3*R_x**2*R.z

    # Initialize a dynamicsymbol using the time variable from F1's frame tree (Remember all frames in
    # F1's tree follow the same notion of time (i.e. same variable for time)

    >>> q1 = dynamicsymbols(F1, 'q1')

    >>> F3 = F1.orientnew('F3', rot_type='Axis', amounts=[q1, F1.z])

    >>> F3.dcm(F1)

    Matrix([
    [ cos(q1(t)), sin(q1(t)), 0],
    [-sin(q1(t)), cos(q1(t)), 0],
    [          0,          0, 1]])

    # Initialize a new spherical coordinate system coinciding with F1

    >>> C = CoordSysSph('C', parentframe='F1')

    # Find the spherical coordinates of cartesian point (3,4,5)

    >>> express(3*F1.x + 4*F1.y + 5*F1.z, C)

    7.0710678118655*C.r + 0.78539816339745*C.theta + 0.92729521800161*C.phi

#Notes

1. If my timeline gets speeded up, I would like to start implmenting basic electrostatics code (which is currently based on `sympy.physics.vector` in one of my branches) using the new framework.

2. I have my university end sems from May 5- May 16, so I would prefer doing a big part of the study of the current core+Prasoons code, till first week of May. So April 21- May 5 may involve quite a lot of discussions with my mentor(s) regarding architectural, API-related stuff.

3. **Jason**: All of the mechanics package currently works around the notion of ReferenceFrames for understanding rotational relations and Points for translational. How will this new MovingReferenceFrame class be able to seamlessly replace what is already in sympy.physics.vector? Will we have to have API breaks in mechanics because of this?

**Sachin**: I don't think so. In most places, the changes would be as simple as replacing `ReferenceFrame` with `MovingRefFrame`. We will have to refactor code at some places though, where mutability-dependent methods like `orient`, `set_ang_vel` etc are called. In such cases, we would be initializing a new instance instead of modifying the old one.

About replacing the functionality of both `Point` and `ReferenceFrame`, a user can ignore the translational-motion methods and params if he just wants to deal with rotation. For eg,

    frame2 = frame1.orientnew(...)

Talking about the `Point` functionality, the user can use a `MovingRefFrame` instance as a point (its origin being the point being talked about) - ignoring the rotational capabilities.

Hence, initialization using a velocity and the boundary condition of position at a certain time would be like

    point2 = MovingRefFrame(parentframe=point1, trans_vel = v, pos_vect_b = p, time=t1)

Here, v would be a function of time, but not p or t1.
The main idea behind the MovingRefFrame supporting both rotation+translation is to be consistent with the classical notion of frames that move in both the aforementioned ways. Moreover, this would also mean that all the information contained in the frame tree about motion of the frames, would be totally consistent.