# Personal Details

Name: Sachin Joglekar

Email and Google Code username: srjoglekar246@gmail.com

IRC: srjoglekar246 (occasionally online)

Github: srjoglekar246

# About Me

I am Sachin Joglekar, a third year undergrad at Birla Institute of Technology and Science. I was a GSoC 2013 student for SymPy, and have been working with the community since October 2012. My major contributions include bug fixes and enhancements to the logic module and then to the sympy.physics.mechanics module.

For the past year, I have been working on enhancing the functionality of the vector framework in the physics package; adding basic vector-field capabilities to it. One of the major changes included bringing out the core, one level up, into the sympy.physics.vector package.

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

This part of the implementation would involve restructuring Prasoon's work, refactoring it wherever needed, to build a good foundation for the vector module to work on. I am not _fully_ familiar with Prasoon's implementations, but am familiar with his API and some parts of his code which Gilbert and I helped him with last summer (especially the API-design of CoordSys and its subclasses, and implementation skeleton of the Vector framework). The new module would deal with 3D spaces _only_, since implementations of n-dimensional spaces in terms of different coordinate systems and motion aspects is beyond the scope of this project.

His code, produced during last year's GSoC, can be seen at https://github.com/prasoon2211/sympy/blob/vector/sympy/vector.

#### The CoordSys classes

These classes represent coordinate systems in 3-dimensional spaces. At the top of the hierarchy is the `CoordSys` class, which acts as the super-class for all types of coordinate systems implemented by Prasoon - `CoordSysRect` (rectangular systems), `CoordSysSph` (spherical systems) and `CoordSysCyl` (cylindrical systems).

At this juncture, it is essential to describe the difference between a coordinate system and a reference frame - something that Gilbert, Stefan, Prasoon and I debated/discussed for quite some time before Gilbert found the solution. A coordinate system is a mathematical concept that helps one describe points or vectors(directions) in space. A reference frame, on the other hand, is the extension of this concept to involve motion (time-dependent quantities). Coordinate Systems may be rotated/translated with respect to each other, _but_ they are stationary.

All of the aforementioned classes would support the standard methods present in the `ReferenceFrame` class, such as `orientnew`, `locatenew` (for translation), and `dcm`. The `orient` method would not be present, since an equivalent immutability-supporting `orientnew` is already a part of the API. Each method would leave the original instance unchanged. There will be extra methods to convert between different types of coordinate systems, and to obtain the base scalars/vectors associated wrt the concerned system.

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

### II) The Dyadic implementation

Dyadics were implemented using the SymPy architecture in PR #2306 (https://github.com/sympy/sympy/pull/2306). The class structure would be similar to `Vector`'s, as can be seen in the PR.

### III) The ReferenceFrame and Point class

Last summer, I had written a `MovingRefFrame` class that could support both rotation and translation. However, it may be more advantageous _and_ flexible to separate the rotational and translational functionality into two different classes - `ReferenceFrame` and `Point`.

The code for the aforementioned class can be seen here - https://github.com/sympy/sympy/pull/2187. The major part of this portion's implementation would be to break the code I had written in this PR into two logical classes, similar to the current structure - with a few changes (Thank god for all the in-line comments I put into the code last GSoC). The changes that would occur, would be-

1. Every `ReferenceFrame` instance would have a default `Point` attached to it. This `Point` would essentially define it's origin.

2. A user will _no longer_ be able to initialize new Points without a 'parent' point. Hence, initializations of type `p = Point('P')` will no longer be supported. To initialize a point, A user would either have to define it's position wrt a frame's origin as `p = frame.origin.locatenew(...)` or wrt another point as `p2 = p1.locatenew(...)` (such that at the root of the tree, you would have points defined wrt the origin of some frame). As with `MovingRefFrame`, even the `Point` class' `locatenew` method would support providing velocities with boundary conditions, to determine translational motion.

3. Unlike the current system, even `ReferenceFrame` would have some methods that talk about translational motion. However, these methods would actually be dealing with the origin `Point` underneath. For example, doing `frame2 = frame1.locatenew(...)` would actually initialize frame2 as a reference frame that has no rotation wrt frame1, but its origin would be located at the given position wrt that of frame1's. This information, regarding relationships between the frame origins, would be stored in the 'managed-world' cache.

4. In tune with 3., if a user did `frame2 = frame1.orientnew(...)`, it would initialize frame2 as a reference frame with some rotation wrt frame1, but frame2's origin would have zero displacement vector wrt that of frame1.

5. Any `ReferenceFrame` initialized like `frame = ReferenceFrame('frame')` would define a new frame tree in the cache - since neither its rotation nor its origin have any relationship with those of some other frame.

6. These classes would also support certain methods that require mutability, like `ReferenceFrame`'s `set_ang_vel`. These would not change the instance itself, but would rather deal with the managed-world/ `World` class instance.

### IV) Helper functions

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

### V) The caching/'world' system

The 'managed-world' system (name not finalized yet), would add a level of memoization+structured caching over the entire `sympy.vector` architecture. In some places, it would allow the module to demonstrate mutability. Some points about the implementation of this idea -

1. The managed world system would be implemented in the form of a `World` class. This would ensure that the entire background framework is explicit, and can be serialized (pickled). We would have helper methods to be able to load a `World` class object, to regenerate the cache/memoization status of a previous session.

2. Essentially, it would be a mutable entity to help make the immutable structures work more smoothly with each other. The objects would remain non-mutated, but the updated information about velocities and motion would be stored in this global cache.

3. The cache would store information about the frame tree (frame-to-frame DCMs, origin `Point` locations, etc) for every tree existing in any given session. The way I see it, every frame initialized as `R = ReferenceFrame('R')` (logically, the root of a frame tree), would create a new 'sub-world' in the 'managed world' framework. 

4. The information about relative motion that would be updated by the user, would _not_ be stored as a part of the frame tree. We could probably use a memoization framework to store the `(frame1, frame2) : relative vel/accln` pairs of information.

Even I have not figured out the complete details of this framework yet, though the basic ideas are clear. I will start planning this out some time in April itself, and put up a blog post about my idea of this design right during the Community bonding period - in the form of handwritten notes, if I have to. I may use the caching work Gilbert has been doing for the SymPy core to help me with building this framework.

# Timeline

This is a rough estimate of the timeline I intend to follow during the GSoC period. I have purposely made it a little pessimistic. This is essentially in light of all the delays that we experienced last year, and to respect the fact that the creation of such a module with SymPy's core as the base will be quite tricky at times. 

### Community Bonding Period

_Objectives_-

Read Prasoon's code thoroughly, draw a basic map of all the classes and their API for the entire module. This would ensure that all the future architectural problems, if possible, would be foreseen early and resolved at the design stage itself.

Figure out the exact details of the 'managed world' system. Write a blog post about this. Also write one with an example showing how all the basic manipulations will happen, in a mock session.

Study the relevant parts of SymPy's core, play around with it to get comfortable with how things are one internally. This stage may involve getting in touch with Stefan/Prasoon if needed, to clarify any doubts - or with Aaron, if I can't understand something in the core.

### Week 1-2

_Objectives_-

Restructure/Refactor and debug Prasoon's code. Make sure that the work is neatly arranged into not-very-large files as in `sympy.physics.vector`. Ensure that the `CoordSys` class and its subclasses work well, along with the `Vector` class framework.

### Week 3

_Objectives_-

Implement the Dyadic framework, with the Vector framework as a reference.

### Week 4

_Objectives_-

Test the work done so far thoroughly, write proper test cases (some long tests also), to ensure that every boundary case is also accounted for. Debug whenever needed.

Write tutorials and Sphinx docs for all the code written till now.

### Week 5-6

_Objectives_-

Start implementing the Reference + Point classes; especially those functionalities that do not require the `World` class. Write function stubs for those that require it. Add tests.

### Week 7-9

_Objectives_-

Implement the 'managed world' caching system. Make sure that this gels well with the rest of the system. Write some tests to ensure that the system is foolproof.

### Week 10-11

_Objectives_-

1. Write some heavy, long test cases for the vector module, to make sure everything's working well together and polish the Sphinx documentation for the new module.

2. Start looking at the `mechanics` code, and start planning on how to modify the work to make it run on the new framework.

### Week 12-13 and Post GSoC

_Objectives_-

Work on the `physics.mechanics` module and ensure it runs on the new module. Debug, with mentor's help, wherever needed. Add appropriate deprecation signs wherever necessary. Decide the fate of the current `sympy.physics.vector` module, if everything's been smooth so far.

Work on the Sphinx docs for the mechanics module, and change them to reflect the new framework's working.

# Example of working (Prototype)

This is a rough mock-session with the proposed module. The example has been taken from the initialization part of the PyDy example 'A rolling disc, with Kane’s method and constraint forces' (the mechanics part of the API will likely remain the same, since immutability isn't an issue there). With the managed world design in mind (Thats going to be the most important part of the project), most of the API remains same.

    #dynamicsymbols will be configured to use the global symbol for time,
    #stored in the managed world system
    >>> q1, q2, q3, u1, u2, u3  = dynamicsymbols('q1 q2 q3 u1 u2 u3')
    >>> q1d, q2d, q3d, u1d, u2d, u3d = dynamicsymbols('q1 q2 q3 u1 u2 u3', 1)
    >>> r, m, g = symbols('r m g')
    
    >>> u4, u5, u6, f1, f2, f3 = dynamicsymbols('u4 u5 u6 f1 f2 f3')
    
    >>> N = ReferenceFrame('N')
    #Initialize a new frame tree in the World system, as a new 'root' frame
    #is created
    >>> Y = N.orientnew('Y', 'Axis', [q1, N.z])
    >>> L = Y.orientnew('L', 'Axis', [q2, Y.x])
    >>> R = L.orientnew('R', 'Axis', [q3, L.y])
    #Update the frame tree as each frame is initialized with orientation info
    #This may seem like its allowing mutability, but these methods will be
    #adding information to the managed world cache - instead of to the objects.
    >>> R.set_ang_vel(N, u1 * L.x + u2 * L.y + u3 * L.z)
    >>> R.set_ang_acc(N, R.ang_vel_in(N).dt(R) + (R.ang_vel_in(N) ^ R.ang_vel_in(N)))
    #Memoize the (frame1, frame2) -> relative vel/accln pairs in the cache
    #A different part of the World class instance would store the info
    #for relative velocities and relative acclns
    #Now the part that changes - regarding Points
    >>> C = N.origin.locatenew('C', locate_type = 'Vel', locate_amount = u4 * L.x + u5 * (Y.z ^ L.x) + u6 * Y.z)
    #C is a new point thats returned. The user _does not_ initialize points as p = Point('P')
    >>> Dmc = C.locatenew('Dmc', locate_type = 'Pos', locate_amount = r * L.z)
    >>> vel = Dmc.v2pt_theory(C, N, R)
    >>> acc = Dmc.a2pt_theory(C, N, R)
    #The above methods use the information stored in the Point instances, with the World cache
    #(the link to which is provided since C is located wrt N's origin)

Lets try another simple vector math problem - involving only coordinate systems and vectors, no motion functionality.

Consider this problem: OABC is any quadrilateral in 3D space. P is the midpoint of OA, Q is the midpoint of AB, R is the midpoint of BC and S is the midpoint of OC. Prove that PQ is parallel to SR

    #Define a coordinate system
    >>> Sys = CoordSysRect('Sys')
    #Point O of the quadrilateral can be defined as the origin of Sys, without loss of generality
    >>> O = Sys.origin()
    #Since O is a Point defined wrt a coordinate system(which will be stationary) and not a frame, its motion/velocity-setting methods will return an error if called
    #Now define point A wrt O
    >>> a1, a2, a3 = symbols('a1 a2 a3')
    >>> A = O.locatenew(locate_type='vect', locate_amount=[Sys, a1*Sys.x + a2*Sys.y + a3*Sys.z])
    #Similarly define points B and C
    #P is the midpoint of OA
    #You could define it wrt O
    >>> P = O.locatenew(locate_type='vect', locate_amount=[Sys, A.pos_from(O) + (B.pos_from(A) / 2)])
    #Or wrt A
    >>> P = A.locatenew(locate_type='vect', locate_amount=[Sys, (B.pos_from(A) / 2)])
    #Another form of API I plan to support
    >>> P = A.locatenew(locate_type='coord', locate_amount=[(b1-a1)/2, (b2-a2)/2, (b3-a3)/2])
    #Similarly define points Q, R and S
    >>> PQ = Q.pos_from(P)
    >>> PQ.__class___
    <class 'sympy.vector.vector.VectorAdd'>
    >>> SR = R.pos_from(S)
    >>> cross(PQ, SR)
    0
    >>> PQ.cross(SR) == Vector(0)
    True
    #Vector(0) would define a zero vector

#Notes

1. If my timeline gets speeded up, I would like to start implmenting basic electrostatics code (which is currently based on `sympy.physics.vector` in one of my branches) using the new framework.

2. I have my university end sems from May 5- May 16, so I would prefer doing a big part of the study of the current core+Prasoons code, till first week of May. So April 21- May 5 may involve quite a lot of discussions with my mentor(s) regarding architectural, API-related stuff.
