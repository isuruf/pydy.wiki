bodies.py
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