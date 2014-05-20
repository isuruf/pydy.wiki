This page is intended to write down all the requirements and features which will be required to write a Generic dynamics visualizer. 

The features and requirements are written in the form of the _use-cases_ and _user stories_ format.

##Use Cases:

The visualizer should ideally be able to visualize output data from any dynamics engine. It should be able to be compatible with atleast PyDy Engine and MotionGenesis Engine.

## User Stories:

### Copied from Adam's project:



======deprecated====================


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