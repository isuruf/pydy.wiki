====Javascript API====

Javascript API would be a simple one. 
We would have one class Canvas for handling both visualizations and animation.
Basic Methods in Javascript class would be as follows:
<code Javascript>

function Canvas(JSONObj){ .. }
//This is the main class for viz. Argument would be the JSON Object 
// Recieved from python server.

</code>

**Initialize Method**
<code Javascript>
self.initialize = function(){ ...}
</code>

This method initializes a basic THREE.js canvas, with a set of axes, a Camera, a Point light,
and a webgl renderer instance. It also builds up the required divs for the canvas.

** add_visualization_frames **
<code Javascript>
self.add_visualization_frames = function()( ...)
</code>

This method sets up the basic static visualization, by parsing the JSON object for the VisualizationFrame objects, which is the initial state of the dynamics problem.
It would be set up as default when the web browser page loads.


** visualize **
<code Javascript>
self.visualize = function(){ ...}
</code>
This method provides mouse controls using TrackballControls.js from THREE.js.
THis is also loaded initially in the web browser.

** add_shape **
<code Javascript>
self.add_shape = function() { ..}
</code>

This method is called from add_visualization_frames, for rendering the various shapes from the VisualizationFrames, and sets their color etc.


** set_initial_orientation **
<code Javascript>
self.set_initial_orientation = function(){ ..}
</code>
As name suggests, it sets initial orientation of the visualization by pulling the very first transformation matrix from each object, and then applying it to respective VisualizationFrame objects.

**run_animation**
<code Javascript>
self.run_animation = function() { ..}
</code>
Runs the animation. This function can be mapped to a button generally marked as play. We can think upon adding 
sliders and fancy stuff as time permits.

**stop_animation**
<code Javascript>
self.stop_animation = function() { ... }
</code>
Stops the animation. Can be resumed from here by hitting the play button(mapped to above method).
It is also triggered by a button.

Comments from Jason:

  * Why is there both an add_shapes and add_vframes? Isn't a vframe just a concept we used on the python side?
  * Should you have a class for a shape/vframe to hold it's data? It would basically just be the json object.
  * You're tests should simply test the input->results for these methods. Many will be very simple. You just check that the json data got mapped to the correct attributes in the classes.
  * self.visualize seems like a poor name choice if it adds in controls. shouldn't it be self.init_trackball or something?
  * What about a render method? Don't you need something that renders the scene in the initial config after you load in all the data from the json file?
  * Will you have a method that can change the framerate?
  * What about a save method? Can we save the animation to a video file?

====Description ====

This page is created to construct an API for pydy-viz, which can be published then.
It would contain all the methods and functions, alongwith arguments and return values.
Only those methods and classes are introduced which are required for visualizations, and are not currently included in the code.

---------------------------------------------------------------------------------------------------------------

====Mechanics====

===Class RigidBody()===

<code python>

class RigidBody():
    def homogeneous_transform(reference_frame,point):
        pass


</code>

This method converts the RigidBody to the reference_frame/point as given in args.
will come in handy when we are visualizing/animating RigidBody from a frame different from the one it was defined in.


             
 
Comments from Jason:
We should move away from using RigidBody as a container for any visualization info, as in Chris's suggestion. He's right. You need to develop an api that support attaching Shapes to a combination of a frame and a point.  Secondly, this will not work as designed because you have no numerical information here. RigidBody only contains symbolics. Thirdly where is the ''.transformation_matrix()'' method? This is a necessary method to produce the symbolic equations your will need. If you want to have a static visualization method for a Shape that has been associated with a point and reference frame, then you will have to pass in a substitution (numerical values) for all the model parameters, the current state, shape sizes, etc. You do not have enough arguments to make that work. Please review the RigidBody object code to understand *exactly* what information it contains.


Comments from Jason: A point alone doesn't have enough information to attach a shape too because a point has no orientation information. Only a sphere shape would work for this. You will always have to associate a Shape with a reference frame and a point.

Comments from Jason (July 4, 2013): I'm of the opinion that the homogeneous transform should not be a method of RigidBody. A VisualizationFrame will always have to be initialized so why not just keep the method only on VizFrame? It will be redundant to have this method on RigidBody.



===Class Shape() ===


<code python>

class Shape(object):
    def __init__(self,name=,pt_list=,color=,origin=):
        pass

</code>

This class initializes a shape. The reference frame is not supplied here. It is rather attached to the visualization frame where the shape is attached to.

We need to provide a point_list for a general mesh shape, or they can be generated in the subclaases, like CYlinder, Cube, etc. by supplying length, radii and origin etc.

Comments from Jason (July 4, 2013): A mesh is generally generated from a N x 3 point cloud matrix. You need the x, y, and z coordinates for each point in the mesh. A point list will not cut it.

<code python>
def load_from_obj(self,file_handle):
    pass

</code>

This can be utilized to load meshes/shapes from blender,CAD etc.

Comments from Jason (July 4, 2013): This is a good idea, but it needs to be fleshed out signficantly. I wouldn't add this to the api design unless you actually plan to spend time to support loading various 3D model shapes.

<code python>
def translate(self, position_vector):
   pass


def rotate(self,rotation_matrix=,quaternion=,euler_angles=):
     pass
</code>
This is useful for orienting/translating our shape accordingly. This is not related to animation.

It is just for initial placing of the shape in the reference frame it is defined in.

// Rather, We can have the translate/rotate methods which were earlier part of Shape, will be instead here, in the form of homogeneous transform only.
Hence, these two methods (rotate/translate) can be removed from here // 

Similarly follows subclasses:

<code python>
class Cube():
    def __init__(self,length=,origin=,reference_frame= .....):
        pass

</code>





===Class VisualizationFrame() ===



<code python>
class VisualizationFrame()
     def __init__(self,name,reference_frame=,origin=,rigidbody=,particle=(particle,reference_frame)):
         pass
</code>
 A visualization frame is defined to hold the shapes and helps the animation(JSON generating) part of the API to be able to match a rigidbody with a shape.Also we can add multiple VFrames to it, which will account for complex shapes of rigidbody.

<code python>
def add_shape(self,shape):
    pass

</code>


In addition to shapes we can add many child frames to a visualization frame, which will have their own shapes attached to them. In turn these shapes from child frames will also be appended to the VFrame._shape list.

<code python>
def add_child_frames(self,[frames]):
     pass
def get_Child_frames(self):
     pass

</code>

Also since child frames would themselves be defined in different refernce_frame/point system.
A homogeneous_transform method would be called on each child frame before adding it to the parent frame.
So that finally a VisualizationFrame is defined in  only one reference_frame/point.


<code python>
def homogenous_tranform(self,reference_frame,point,rigidbody=,particle=(particle,reference_frame)):
    pass
</code>

like many other methods, this homogenous_transform can take reference_Frame/point either explicitly or from a rigidbody or particle/reference_frame supplied in optional args.

Also we can include homogeneous transform matrix manually too by some method like

<code python>

def set_hom_tranform_matrix(self,4by4_matrix):

</code>

This can be used like the following bicycle wheel example, assuming only 2 spokes(we can also add many ).

<code python>
wheel = Shape(...) #for wheel
spoke1 = Shape(...)
spoke2 = Shape(..)

VFrame1 = VisualizationFrame('spoke', ..)

VFrame1.add_shape(spoke1)
Vframe1.set_hom_matrix(4by4_matrix)
Vframe2 = Visualization_frame('total_wheel',rigidbody = some-predefined-rbody)

Vframe2.add_shape(wheel)

VFrame2.add_child_frames(Vframe1) 
  
 #One containing spokes is oriented according
 #to set_hom_matrix() arg and can be rotated 
 #in respect to r_frame/point of 
 #VFrame2 too after it becomes a child frame.


#and then  ..

VFrame2.translate/rotate( ... )

</code>


We can save a VFrame into a JSON ... 

<code python>
def generate_json(self)
    pass
</code>
the method for generating JSON would bring about a little more modularity in the structure. Instead of generating all the json on the Scene, we can call this method iteratively for all VFrames included in a Scene class. Then they can be appended to general features/data of a Scene, like backgrnd color, width/height of the canvas etc.

 
// I am not sure whether to map/attach rigidbodies or particles to VFrames or we can define a new class(MultiBodyDynamicsVisualizationFrame or MBDVFrame) as mentioned by Chris. //



===Class Scene() ===

<code python>
class Scene():
    def __init__(self,name,reference_frame,point,rigidbody=,particle=(particle,reference_frame)):
        pass
</code>


Scene is used for finally wrapping all the visualization stuff and simulation data(numerical) and generating JSON objects from them.

<code python>
def add_vframes(self,frame)
    pass

</code>
we can add many Vframes to a scene. Since each VFrame can generate its own JSON when we call on the generate_JSON of a Scene, it justs calls on them recursively and wraps the JSON for each frame to a final JSON object. The structure of a JSON object is also described below.


<code python>
def generate_json(self)
    pass

</code>


Also a Scene class would have methods for combining the simulation data (numerical) obtained from KanesMethod and subsequent integration using odeint().
There would be a different class for carrying out simulation and getting numerical data, class Simulation


<code python>
def add_simulation_data(self,simulation_data)

</code>


and off course a display method, which can fire up a server, or display in an IPython notebook

<code python>

def display(self)

</code>


===class Simulation===

This class is used for handling numerical code generation, the output data from here is utilized in generating JSON for animations.
Details for this class need to be discussed.











<code python>
>>> # you've done all the work to create the model and the frames/points for the visualizations, you will then need to do something like:
>>> numerical_integration_output = integrate(kane, initial_conditions, parameter_values, list_of_visualization_frames) # this outputs a dictionary of time histories for all states and all output variables i.e. the time histories of the transformation matrices of each visualization frame you created
>>> # then you can pass that numerical data to your Scene
>>> scene = Scene(global_ref_frame, camera_object, visualization_frames, numerical_integration_output)
>>> scene.visualize()
Your visualization is avaiable at http://localhost:8000, please point your browser there to interact with it.
</code>


====Illustrative Example ====
Here is an illustrative example for utilizing the above API to animate a physical pendulum, with a mesh as the bob(RigidBody)

<code python>

from sympy.physics.mechanics import *
from sympy import symbols

q = dynamicsymbols('q')
v = symbols('v')
g,t,l = symbols('g t l')



I = ReferenceFrame('I')
A = I.orientnew('A', 'Axis', [q, I.z])


O = Point('O')
O.set_vel(I,0)

CoM = Point('CoM')
CoM.set_pos(O,l/2 * A.y)
CoM.v2pt_theory(O, I, A)



#Defining a RigidBody
mass = symbols('mass')
Ixx = symbols('Ixx')
Iyy = symbols('Iyy')
Izz = symbols('Izz')

inertia = inertia(A,Ixx,Iyy,Izz)
bob = RigidBody('bob',CoM,A,mass,(inertia,O))

#Now we set force on bob
force = [(CoM, -mass * g * I.y)]
kin_diff = [v - q.diff(t)] 
q = [q]
u = [v]
kane = KanesMethod(I, q_ind=q, u_ind=u, kd_eqs=kin_diff)
fr, frstar = kane.kanes_equations(force, [bob])
print fr, frstar

#Now we create a Shape ...
bob_shape = Shape('bob_shape',pt_list = [(0,1,1),(2,1,1),(1,1,2)],color:'RED')
#The points in point_list can correspond to any referenceframe.
#When attached to a VisualizationFrame, they are w.r.t referenceframe and origin
#of that particular VisualizationFrame

my_viz = VisualizationFrame('myviz',rigidbody=bob)
## The rigidbody argument used here is *only* for picking up referenceFrame and 
#origin point from rigidbody, nothing else

#We need something to help know VFrame which rigidody's numerical data to use for
#the animation. This is a broken end for now.


simulation = Simulate(Kane,initial_conditions,time_intervals)
simulation.generate_JSON()

#This part is the numeric code generation part.
#We would be having different JSON files for handling simulation
#Data of different RIgidbodies, particles etc.
#For example the q, time etc. for our rigidbody bob, would be saved in a 
#different file, say bob_simulation.json. and it would be called by 
#Scene class for handling the data and mapping it to shapes/visualizationFrames.



my_scene = Scene('my_scene',reference_frame=I,origin=O)
my_scene.set_width(800)
my_scene.set_height(800)
my_scene.add_vframe(my_viz)
my_scene.add_simulation_data(simulate)
my_scene.display()

</code>

====JSON Format ====
Here is a basic JSON format for  passing data to the Javascripts. Suggestions are welcome.

<code>


[Scene:
       {name:'my_scene_name',width:'800',height:'800'.
         vframes:{ 
                  name:'my_viz'
                  shape:
                        {bob_shape:
                                 {name:'my_bob_shape',pt_list:[],origin:()}
              
                 rigidbody:
                        {bob:{simulation_data:'bob_simulation_data.json'}}},

                 { name:'my_viz2'
                  shape:
                        {bob_shape:
                                 {name:'my_bob_shape2',pt_list:[],origin:()}
              
                 rigidbody:
                        {bob2:{simulation_data:'bob_simulation2_data.json'}}
                  }


       }

]  

                 
        
</code>



 




==== Javascripts ====

**filename**:
        * **visualize.js** (//Or just something like Main.js?//)

**Description** :  Takes the JSON object, extracts data from it and relevantly calls different other scripts.
         


**filename**:
        * **Cube.js**(// Or rather Shapes.js?, containing all basic shapes and one default mesh shape.//) 

**Description** :  Creates function for creating a cube, and returns a Geometry Object, which can be rotated, or translated in visualize.js
  
//Similarly other basic shapes can be inferred//




                           
====Concerns====

  - We need to add simulate to RigidBody, or shape? SO that we could enter time intervals, and get output positions, rotations.

  -  How to pass JSON objects to .js scripts.?






====Comments ====
Please mention all the modifications,new implementations, ideas here ..


====Stuff from previous page====

Comments from Jason: Tarun, please integrate anything from below into the api above that needs to transfer and delete the rest that is old hat.

===RigidBody===

Has the symbolic mass (Symbol), mass center (Point), inertia (Dyadic), and a frame (ReferenceFrame).

==New methods==

We need a method that produces the symbolic output equations (functions of state and time) needed for the visualization software. In general this is the location of some point and rotation matrices as a function of time. This is often a 4 x 4 matrix that provides the needed position and rotation information.

<code python>
.four_by_four() # returns a symbolic matrix with the 4 x 4 matrix as a functino of time and state
</code>

===Particle===

Has the symbolic mass and point. This is similar to RigidBody except simpler.

<code python>
.four_by_four()
</code>

But what you really want is the transformation time history equations for the shape that you associate with a RigidBody. The Shape may be rotated with respect the RigidBody's reference frame and the default point for that shape my not lie at the same place as the center of mass of the RigidBody. So this method for generating the symbolic equations either needs to augmented by information about the's shapes position and orientation relative to the rigid body or this can happen later in the work flow when a shape is introduced.

One example is:

<code python>
A = ReferenceFrame('A')
B = A.orientnew(...) # rotate with constant variables
cube = Shape(..)
body = RigidBody(..., shape=cube, position_offset_from_mass_center=1 * A.x + 2 * A.y + 3 * A.z, shape_frame=B)
# The following call would by default give you the 4 x 4 transformation matrix of the RigidBody, but if there is a Shape associated with it, then you would add the flag to get the 4 x 4 transformation matrix of the Shape which is "attached" to the body
body.four_by_four(shape=True) 
</code>

You could also imagine associating a RigidBody with a Shape and the four_by_four method would only be available from the shape.

===KanesMethods/LagrangesMethod===

These provide the symbolic equations of motion in the form $M \ddot{x} = f(x, \dot{x}, t)$. These equations must be converted to a first order numeric form for numerical integration. The numerical state time histories are then available. These time histories can be used to as inputs to various functions of time, for example the 4 x 4 transformation matrices.

A simulation function/class should be able to take the standard form of the equations of motion (most likely the Kane and Lagrange objects directly), realize that there are shapes attached to the rigidbodies, generate the numerical forms of the odes and the output equations [four the 4x4 matrices for each shape/body], then integrate the equations of motion for numerical results. The resulting data should include the all time histories necessary for visualization of each body and meta data about the shapes (size, color, etc). This data object should then be able to be passed to a Canvas for rendering.

One idea:

<code python>
# EoM generation code
.
.
.
body1 = RigidBody(...)
body2 = RigidBody(...)
.
.
kane = KanesMethod(...)

# now lets add info about 
cube = Shape(...)
sphere = Shape(...)
body1.add_shape(cube, ...)
body2.add_shape(sphere, ...)

# The following would do a lot.
# 1. generate numerical code for odes and output equations for animations
# 2. integrate the equations to generate time histories and compute output results

result = simulate(kane, initial_conditions, constants, include_animation_output_equations=True, additional_output_equations=[list of symbolic equations that are functions of state and time])

# result would have all information needed to pass to the js code for in-browser viz
scene = Scene(result)
scene.visualize() # browser pops up
</code>

===Shape===

Has position, rotation, color. The position of a shape has to be relative to the center of mass of a RigidBody.

Maps to a 3D object (object3D) in three.js

<code python>
self.raw_js = ''' var myshape = Object3D( ...) '''

Shape.__init__(position, rotation, color)
</code>

position = time series of positions
rotation = time series of direction cosine matrices

Note: these may be the 4 x 4 transformation matrix instead: http://blogoben.wordpress.com/2011/06/05/webgl-basics-5-full-transformation-matrix/


Do you want to have a sub class for each standard shape?

=>We will have subclass for some of the basic standard shapes alongwith methods/subclasses for extrusions(2D shapes ectended in 3D), and Lathe Geometry (building shapes from a set of points by traversing from one to other).

Jason: I don't think it is necessary to write a bunch of code for extrude shapes or revolved shapes. There are libraries that take care of these kinds of things already. You probably should implement all basic primitives that WebGL/three.js offers and then have a general way to add any arbitrary mesh (these meshes would be generated by some software that is built to do that). But I do like the idea of building basic shapes that are collections of several primitives by boolean operation. That might be easy and useful.

Do you want the ability to assemble boolean shapes from standard shapes?

How will you load a general mesh for a shape instead of a standard geometric entity? i.e. how can I attach something random I draw in CAD or Blender, etc?

=>The default Shape can be mapped to a general mesh, if no other geometry is specified, or to the specific geometry or combination of geometries, if they are explicitly defined and added to the Shape object.

Also a python script can be written to import the shapes from CAD/blender and store it as a. Shape object ..

<code python>

shape = shape_importer(cad/blender_output)

type(shape)
>>><Shape.Object>

</code>

===Camera Location ===
Another important consideration is the location of the camera.
One approach is to  add a flag to the ReferenceFrame class to  indicate an active reference frame.

<code python >
Myframe = ReferenceFrame(...)
Myframe.active = True
</code>

Then we can  keep the camera according to the active ReferenceFrame at the time when call to visualize is made .


===Interaction Of Python with Javascript ===

===Method 1:===

The interaction of the python generated positions,rotations,shape information data can be visualized in Javascripts by using server client communication between python and browser(compatible with webGL's).
Continuing with the Scene.visualize() method


<code python>

scene_handle = Scene(simulation_data)
scene_handle.visualize()     #Fires up a server, and a browser window pops up.

</code>

Once the browser is loaded with Javascripts, It sends a request to the server, for the simulation data, which can be send via POST request to the relevant url, which can be handled either by Http Library available in core python, or some light-weighted Http modules, like bottle/flask.

===Method 2:===

Another approach to this can be to create the Javascripts required inside the method and then passing the generated Javascript to the browser/IPython-notebook.
something on the lines of this.

<code python>
class Scene(object):
    def __init__(visualization_data):
        self.js_data = ' var my_scene = Scene(...); render(scene);'


    def add_shape_to_scene(shape_object):
       #After extracting relevant information from shape_object  
       #....
       #..
       #.
   
        self.js_data.append('var object = Scene.add(shape_object)')   

    def visualize():
        #If called from IPython, this will create canvas in the cell output
        #else, it will open up a browser, and display the scene.

        publish_Javascript(self.js_data)    
</code> 

How the Javascripts for visualization are written would depend on a large extent on the choice of interaction method, but they would be completely modular, and all the general javascript functions would reside in separate script files, and can be called from each other or by interacting python methods.

====Thoughts===

In the sympy.physics.mechanics RigidBody and Particle classes there should
probably be methods for generating symbolic expressions for the translational
and rotational data needed.

The visualization portion should be indepedent of mechanics (in SymPy) much like Adam Leeper's solution. We should simply take the required inputs (translation/rotation time histories, body shape type, color, etc) and display an animation screen.

We should write a class that takes the EoM in $M\ddot{q} = f(q, u, t)$ form plus output equations y = f(q, u, t) so Lagrange or Kane can be used, extracts the webgl info from RigidBody and Particle classes for the y equations, the initial conditions and parameter values, and generates the simulation of results with the state time histories and the output time histories (which are the required webgl time histories). These results can be passed to the WebGl scripts.

The IPython notebook has basic functionality for embedded javascript. Contact should be made with the Ipython group to inquire about the latest.

It will be nice to have visualizations that can be displayed from the python interpreter (i.e. browser opens up and animation plays, without ipython) and to make use of the display functionality for inline ipython notebook viewing.