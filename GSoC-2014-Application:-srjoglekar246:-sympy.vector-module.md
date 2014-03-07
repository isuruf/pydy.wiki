# Personal Details

Name: Sachin Joglekar

Email and Google Code username: srjoglekar246@gmail.com

IRC: srjoglekar246 (occasionally online)

Github: srjoglekar246

# The Project

### Why this project?

## Implementation

This is a sketch of how the proposed module would be implemented. Since most of the stuff described in this section derives from work already done by me (with Gilbert's help) last year or by Prasoon, the level of ambiguity is likely to be quite less.

The first focus would be to create a stable vector calculus framework for use by any existing/future vector-dependent module in SymPy. Once the core is ready, I will get to work on basing the `sympy.physics.mechanics` code on this module, in a separate branch.

(This part will contain information about restructuring of Prasoon's work, coming soon...)

### II) The MovingRefFrame class

This is an extension of the stationary `CoordSysRect` class. While the coordinate system is just a mathematical way of denoting points in space (the same point can be denoted differently by different frames that have arbitrary rotations wrt each other), the `MovingRefFrame` class would extend it to bring in the concept of motion.

This class would be a merger of the `ReferenceFrame` class with the `Point` class from `sympy.physics.vector`. Unlike a `ReferenceFrame`, a `MovingRefFrame` instance would have translational _as well as_ rotational properties, wrt a parent `MovingRefFrame` (The 'root', or the first instance, will have parentframe=None). The 'origin' associated wrt each `MovingRefFrame` can be thought of as a `Point`, hence avoiding the need for an extra class.

This class was already implemented by me with regular inputs by Gilbert, last summer. The PR can be seen at - https://github.com/sympy/sympy/pull/2187 (It also contains code for some helper functions and a `Particle` class).

**API**-

1. _The initializer_

This would take in as inputs information about the parent frame, and the motion properties in terms of translation and rotation. Each of these can be given as a vectorial function of time, with relevant boundary cases. For example, a user could provide a velocity (as a function of time) and the position vector of the frame wrt the parent at any time 't1'. Using the velocity and the position boundary condition, the translational motion of the frame's origin could be perfectly defined wrt the parent. Similarly, the rotational motion can be set either by giving explicit orientation or by providing a vectorial function of time with relevant boundary conditions. The initializer, as per Gilbert's suggestion, also allows a frame to define it's translational motion wrt _itself_. This would be done by providing a tuple as the relevant parameter instead of a vector (Such a vector will not be possible to generate, since the frame itself hasn't been initialized yet. Internally, this is done by first initializing a temporary 'fixed' frame inside the initializer itself, and then using this frame as a parent to define the actual frame's translational motion.

(The exact API, with the relevant parameters can be seen in the aforementioned PR. Ot is also to be noted that the first `MovingRefFrame`, with parent `None` will define its own variable for time. All `MovingRefFrame` instances in the resulting frame tree will _share_ this time variable, to maintain consistency. The time parameter can be obtained by `framename.time`)

2. `convert_pos_vector(pos_vector, frame)` - Convert a position vector defined in another frame to this frame

3. Relative motion methods - `pos_vector_in`, `trans_vel_in`, `trans_acc_in`, `ang_vel_in`, `ang_acc_in`, `dcm` (`dcm` would be inherited from `CoordSysRect`).


### III) Helper functions

The following would be similar in functioning to the corresponding functions implemented in `sympy.physics.vector.functions`.

1. `get_motion_params`

2. `express`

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

Dyadics were implemented using the SymPy architecture in PR #2306 (https://github.com/sympy/sympy/pull/2306). The basic class structure is as follows-

#### `Dyadic` class

This denotes the super class for all dyadics, and implements all the methods necessary for basic functionality associated with them. Thus, every 'dyadic' would be an instance of a _subclass_ of this class. The user would never initialize any instance of the `Dyadic` class or its subclasses. Dyadics, like in the current architecture, would be initialized only by the necessary methods/helper functions. Extends the `Expr` class from the SymPy core.

**API**-

a. `cross`, `rcross`, `dot`, `rdot` are self-descriptive, and implement the corresponding dyadic tensor functionality.

b. The `components()` method returns a dict mapping every `BaseDyadic` to the corresponding measure number (this is implemented by every subclass in its own way- its a part of the API to maintain OOP consistency).

c. All the operational methods- `mul`, `rmul`, `add`, etc. would initialize the corresponding sub-class. The sub-class' initializer would then take care of the details. For example, the multiplication method would just return `DyadicMul(self, other)`. This is in tune with the rest of SymPy's architecture, which just calls the required subclass of `Expr` for any given operation.

d. `dt` - Returns another dyadic, similar to current vector framework.

This class' instances would raise Exceptions for all unsupported operations on them, for e.g. factoring, which `Expr` _does_ support.

#### `ZeroDyadic` class

This represents a special case of `DyadicMul` in which the measure number = 0. The `components` method for this one returns an empty dict. Its `new` method implements a kind of caching to ensure only one instance of `ZeroDyadic` exists per session. This class has not been implemented in the PR.

#### `BaseDyadic` class

This denotes the _basic_ unit of all dyadic expressions, of the type (N1.x | N2.y). I plan to implement caching for `BaseDyadic`s (not implemented in the PR). This would ensure that any BaseDyadic denoting a particular outer product of basis vectors is created only _once_ in every session. 

The `components` method for this one returns itself, mapped to the scalar '1'.

#### `DyadicMul` and `DyadicAdd` classes

The `DyadicMul` class denotes any dyadic of the type 'some_scalar * some_BaseDyadic' (except when the scalar is Zero). A `DyadicAdd` instance corresponds to the sum of any dyadics (differences would just be `DyadicAdd`s with negative numbers as the `components()` return dict values) (Again, exception being evaluation to a `ZeroDyadic`). 

The `new` method of these classes does all the heavy-duty processing - hence, if you multiply a `DyadicMul` instance with a `DyadicAdd`, a `DyadicAdd` is returned instead of a `DyadicMul`.

### V) The Particle class

This has been implemented in PR #2187. This class would mimic the entire API of the current Particle class, with one small change - its initializer, instead of taking a Point (which would not exist in the new framework), would take translational motion parameters (wrt a parent frame) similar to the `MovingRefFrame` class.

Internally, every `Particle` instance would have a `MovingRefFrame` instance corresponding to it, with no rotational motion present. The origin of the internal frame would denote this particle's position. This is done to be in sync with the basic SymPy constraint of immutability.

# Timeline

This is a rough estimate of the timeline I intend to follow during the GSoC period. Though the project chiefly deals with refactoring/cleaning up/interfacing previous code and then basing mechanics on it, I have purposely made it a little pessimistic. This is essentially in light of all the delays that we experienced last year, and to respect the fact that the creation of such a new module with SymPy's core as the base will be quite tricky at times. 

### Community Bonding Period

### Week 1-2

_Objectives_-

### Week 3-4

Objectives-

### Week 5-6

_Objectives_-

### MID-TERM EVALUATION

### Week 7-8

_Objectives_-

### Week 9

_Objectives_-

### Week 10-11

_Objectives_-

### Week 12

_Objectives_-

### Week 13

Buffer period.


#Notes

* Wherever possible, function memoization would be used to speed up things, and to avoid re-computations as far as possible. This will mostly be accomplished using SymPy's `@cacheit` decorator.