####bodies.py - contains default body.

1. Body - Base class of bodies and subclass of sympy.RigidBody. I have tried many ways but I don't think its a good idea to include this into sympy.RigidBody but as it is a subclass of rigidbody, It can be easily merged into RigidBody.
Attributes:

    - name
    - reference_frame
    - center_of_mass
    - mass
    - parent
    - child
    - system

2. Ground - One of the many specific body types. Root body in every system.

    - parent = None
    - child = instance of Body

####System
Will support current method of system creation as it is and will add a parameter ``method='joints'`` to define a system using joints. It will have following methods:

    - add_joint - will be used to add joint to the system and its parent and child to the body list.
    - add_body - body can directly be added instead of after connecting with a joint.
    - apply_gravity - applies gravity the the system in the direction passed a parameter.
    - visualize - gets the eom and creates a visualization based on it.
    - get_eom - create the EoMs using the data available. Iterates over all bodies in the body list and create Kanes' object.



####Joints.py - Defines a base class and some specific classes

1. Joints - Base class of all joints, requires parent and child bodies as parameters.

    - parent body
    - child body

2. PinJoint - Subclass of Joint, defines a pin joint at a position defined by vector supplies as paramters. Sets angular velocity of child w.r.t parent.

    - parent body
    - parent vector (optional) from CoM of parent to pinJoint point.
    - child body
    - child vector (optional) from CoM of child to pinJoint point.
    - axis - optional - axis of rotation of bodies.

####Utils.py - Defines common properties like mass, length, 
```
class Body(RigidBody):
    """Base class of every body"""
    def __init__(self, name):
        self.name = name
        self.reference_frame = ReferenceFrame(self.name + "_Frame")
        self.center_of_mass = Point(self.name + "_CenterOfMass")
        self.center_of_mass.set_vel(self.reference_frame, 0)
        self.ground_inertia = inertia(self.reference_frame, 1, 1, 1)
        self.inertia_tuple = (self.ground_inertia, self.center_of_mass)
        self.mass = Symbol(self.name + "_Mass")


        RigidBody.__init__(self, self.name, self.center_of_mass,
                           self.reference_frame, self.mass,
                           self.inertia_tuple)


class Ground(Body):
    """Root body in every pydy.system.System when created using joints.

    """
    def __init__(self, name):
        Body.__init__(self, name)
        # TODO
```

Joints
```
class Joint(object):
    def __init__(self, parent, child):
        self.parent = parent
        self.child = child
        # TODO

class PinJoint(Joint):
    def __init__(self, parent, parent_vector, child, child_vector, axis=None):
        Joint.__init__(self, parent, child)
        # TODO

class RevoluteJoint(Joint):
    def __init__(self, parent, child, **kwargs):
        Joint.__init__(self, parent, child)
        # TODO

```
System
```
    def add_gravity(self, direction=None):
        """Assigns gravity, by default in the direction of reference_frame.z
        """
        if direction is None:
            direction = self.reference_frame.z
        self._apply_gravity()
        # TODO

    def _apply_gravity(self):
        """Applies gravity force to each body in body_list. Called after calling
        add_gravity and also when a new body is added."""
        # TODO

    def add_body(self, body):
        """Adds body to the body_list, assigns system to the body, gravity. Only
        called when body is not connected to any joints. If it is create a joint
        first and then add joints to the system
        """
        # TODO

    def add_joint(self, joint):
        """Adds joints to the system and body involved in creating the joints to
        the system
        """
        # TODO

```