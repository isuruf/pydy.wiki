This project will have five thing that will be implemented.

1. Bodies
2. Joints
3. Forces
4. Constraints
5. Events

And the aim will be to simplify:

1. Describing the system’s geometry and configuration,
2. Specifying the way the system can move, including constraints on its motion,
3. Describing the external forces and moments on the system.

###Bodies
Main class is sympy.physics.mechanics.RigidBody . This is pretty much self sufficient thus, instead of creating a separate class I will use this one. Apart from it we can define some specific classes from a more prototyping, 

1. Ground: This will serve as a root reference frame.
2. Linear: A one dimensional massless rod. Useful in systems like pendulum.
3. Massless: A massless body. 

Linear and Massless are subclasses of RigidBody and Ground has just a reference frame associated with it.

###Joints
Joint's contructor will take both the bodies , parent and child. The advantage is that we have a parent child relationship in each body-joint class and we have bodyInfo form RigidBody class at a single place. This can be very useful. Also, to support points and velocities, this will be a proper approach. It will have subclasses to specific joints, i.e:

1. Pin (Revolute Joint)
2. Screw
3. Custom, etc

More can be added once we have the basic code in place. 

###Forces

###Constraints

###Events
As mentioned by Chris in his code (pydy-linkages) Its a good idea to cache mass-matrix and add event and reporter to the code to invalidate the mass-matrix to improve performance. Sympy supports caching , thus, I will implement Events and Reporters.
