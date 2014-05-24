This page is intended to write down all the requirements and features which will be required to write a Generic dynamics visualizer. 

The features and requirements are written in the form of the _use-cases_ and _user stories_ format.
The visualizer should ideally be able to visualize output data from any dynamics engine. It should be able to be compatible with atleast PyDy Engine and MotionGenesis Engine.

##ToC:
 - [API Discussion meeting summary](#api-discussion-summary)
 - [Meeting discussion points(Thursday, 22nd May, 2014)](#meeting-discussion-points)
 - [Use Cases](#use-cases)
 - [User Stories](#user-stories)


<a name="api-discussion-summary"></a>
## API Discussion meeting summary

 - The new visualizer will be started off a fork of MG-View in a new repository:
   <https://github.com/motion-view/mgview>.
 - It will span upto midterm evaluations(by GSoC timeline)(tentatively!).
 - The format of JSON consumed by the visualizer is as follows:
    - A JSON file to describe the scene in the visualization(shape, objects, colors etc.). Any changes brought in the scene interactively will be saved in this JSON file. Its general structure will be as follows:
```JSON
{"name":"an-awesome-scene",
 "camera-settings":"Perspective/orthographic, and camera position",
 "background-related-stuff":"image/etc.",
    "objects":{
        "object1":{
            "a-reference-to-simulation-data":"for-allowing-motion-on-this-object",
            "specification1":"some-spec",
            "specification2":"some-spec",
            "other-specs":"pfff"
                  }
              }

 }
```

  - Another JSON file containing simulation parameters(in the header), and simulation data:

```JSON
{"simulation-parameters":{
    "parameter1":"those-which-control-dynamics-like-length-mass",
    "parameter2":"another-one"
    },
 "simulation-data":{
    "cross-reference-to-object":"which-this-data-will-put-into-motion",
    "data-frames":"either 4x4 matrices,or some common compatible data stream"
    }
}
```

 - Since we will be working on a fork of MGView, Its core API will be used(making desired changes wherever relevant).

 - UI(frontend) will be more like current MGView, with additions to modify simulation parameters, and to easily provide IPython Notebook support(renderable in IPython output cells).

 - The code generating JSON from PyDy side will need to be re-written, to be able to produce the data in the new format.


<a name="meeting-discussion-points"></a>
##Meeting discussion points(Thursday, 22nd May, 2014)

Points to be discussed for Thursday meeting:

  - Which part of MG and PyDy Visualizer is to be kept in the generic visualizer.
  - What new parts needs to be added, for added functionality.
  - A general Javascript API structure(Javascript API, should we be using AngularJS?)
  - A general UI structure(inclined towards PyDy-visualizer or MGView?).
  - GSoC related deliverables(what needs to be covered in GSoC and
    what can be done after the project duration)
  - Anything others want to discuss!(includes Soccer, and girls!)

<a name="use-cases"></a>
##Use Cases:

TODO

<a name="user-stories"></a>
## User Stories:


 - Create base framework:
     - As a developer of the application, I want a basic framework on which to build additional features.

 - Come up to speed with AngularJS:
     - As a developer of a web application, I want to learn about writing modular AngularJS elements so that I can develop a clean, scalable application

 - Design and write scene model class:
     - As a developer of the software, I want to have a robust scene model class.

 - Construct three.js scene from SceneModel:
     - As a developer of the software, I want to be able to construct a ThreeJS from a scene model so that I can have introspection into the state of scene model.

 - Load and pre-process data files:
     - As a developer of this software, I want to load and store the motion data in an efficient data structure, so that I can easily query data in other parts of application

 - Create new object geometry from the GUI:
     - As a user of the software, I want to be able to add and modify visual geometry to the scene from the GUI so that I can compose my scene without using backend code. I should be able to save the new visual geometry in JSON format.

 - Keyboard shortcuts:
     - As a user of the software, I should be able to perform various functions with easy to use/intuitive keyboard shortcuts.
     
 - Control Animations: Play, Pause, stop, loop
     - As a user of the software, I should be able to perform the above mentioned functions, both from GUI buttons, as well as
     by using keyboard shortcuts
 
 - Seek to particular frame: 
     - As a user of this software, I should be able to seek to frame at a particular time, using the GUI seek slider.
     
 - Switch Cameras:
     - As a user of this software, I should be able to switch between multiple camera, when the scene involves multiple cameras.
     
 - Change Simulation parameters:
     - As a user of this software, I should be able to change simulation parameters of the system, using the GUI, and then rerun the
     simulations with new parameters, and then again visualize the new data generated.
     

 - Display output data from Console(which is sent to stdout):
     - As a user, I should be able to read the output text, typically the output of python `print` statements, in the GUI, to 
     figure out any errors or tracebacks, as well as results(symbolic EoMs etc.)
     
 - Display axes, labels on Canvas:
     - As a user of this software, I should be able to see the axes, and labels in the GUI itself, so that is is easy for understanding the system by seeing the visualization.
     





=======================================deprecated=====================================================


###Various requirements:

  - A decent looking UI: The visualizer should have a decent User Interface which should be easy to navigate and control the visualizations. It should be simple and intuitive!

  - Better parts of User Interface of both, existing PyDy Visualizer and MGVIew, which include:
     - Control animations - start, pause, stop and loop.
     - Seek to particular frames with a slider.
     - Switch between different camera frames
     - Keyboard shortcuts
     - Displaying axes and directions in the visualization(as in MGVIew)
     - Interactively modify the shapes and sizes of objects, and re-save them in the JSON file(overwrite or new)
  - Controls/widgets to control/modify the parameters of various objects/bodies, and send the modified controls to Python backend(Via IPython Kernel).
 
  - Slight modification in the UI should allow it to be used as demonstration canvas for the upcoming PyDy gallery, which will host various visualization examples.

  - A widget/DOM element to display the output normally outputted in the STDOUT of the python side. It will be useful for debugging purposes, as well as provide an idea of the progress of the simulations(usually by the use of print statements in the program)