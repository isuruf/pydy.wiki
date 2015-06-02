
1. I will raise a PR once in 1-2 days.
2. Documentation will be included within the PR for easy review.
3. Please refer to the implementational details for more info. (https://github.com/pydy/pydy/wiki/GSoC-2015-Implementational-details-(Sahil-Shekhawat))

##Week 1
Note: I am taking this week lite so that I can fill the gap of concepts by studying.
1. Finish the API design by constantly discussing it with community.
2. Build a prototype of building systems by just joining links.
3. Write tests for the new API design to ensure that it doesn't break.

## Week 2
1. Work on Body class and complete all of its pre-decided methods and functionalities.
2. Work on specific body classes. Some of them are:
   
    1. **Ground**
    2. **Linear**
    3. **RigidBody**<br>
(more to be decided in Week #1)

**Note from Jason:** We have a RigidBody class in sympy.physics.mechanics already. We need to decided if we will use the same RigidBody class or something new. If you can create a RigidBody before defining it's reference frame and point relationships then maybe this just needs to be extended or subclassed. Experiment with creating RigidBodies and then modifying the underlying ReferenceFrames and Points. Btw, what is "Linear"? Also, I think Ground can just be a subclass of RigidBody or ReferenceFrame. The ground is usually not considered a RigidBody, or it is and it has infinite mass.

**Replies from Sahil:* I worked on some examples and SymPy's RigidBody will work just fine. There is not need to create a separate RigidBody . Linear is just a massless , one dimensional rod. I thought it will be useful to describe many systems. I am thinking of developing many such bodies which can be used instead of creating everytime from RigidBody but that of secondary importance.

## Week 3
1. Work on the Joints class and finish all of its functionalities.
2. Work on defining specific joint's classes which includes:

    1. **Cardan joint**
    2. **Prismatic joint**
    3. **Revolute joint**
    4. **Spherical joint**

Note from Jason: This is a good start for the joints. Basically each joint should manipulate the ReferenceFrames and Points that are part of the two RigidBodies that are joined by the joint. Experiment with that.

## Week 4
1. Work on the system's class integration with the API
2. Fix bug and complete left out documentations.
3. Work on some unexpected things.

##Mid-Term Evaluation
By this time, We will have Body, Joints and their subclasses to define a system. System will be integrated to work with them, supporting current way to defining a system.(Note: Force class will not be implemented yet)

Note from Jason:
System currently is constructed with a completely defined `*Methods` class. We probably need to allow a System to be defined with no args and then have methods that allow bodies, joints, and forces to be added to the system. We can probably modify the current system to allow this. It may have to introduce a backwards incompatibility, but we'll see.
