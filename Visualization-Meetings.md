
====Meeting (9th September 2013)====
  * Discuss a working version of PyDyViz. (from here .
  * Future additions on the project(Javascript features, from pydy_viz side etc.)
  * Status of all the PRs
  * Blog
  * Timeline for final weeks. What to be done by soft pencils down and what to be done by hard pencils down.

====Meeting (29th August 2013)====
  * Javascript keystrokes.
  * Sphinx docs layout.
  * Discuss examples to include in the new package.
  * pending PR's
  * Name of pacakage
====Meeting (22th August 2013)====
  * Javascript coding, basic functionality requirements
  * converting 2D array to 1D, in python or JS, (for transformation matrix).


====Meeting (17th August 2013)====

  * Finalize Javascript API. 
  * Find some solution to control framerate.
  * Licence type for PyDyViz.
  * whether to include Jasmine src in manifest.
  * Some stuff on JS tests, How to write tests for some methods.

====Meeting (8th August 2013)====

  * Discussion on Javascript API
  * Removing IPython dependency, instead using a similar structure for handling JS requests.
  * Remaining Python tasks. Is the code all merged? Can I run the tests?
  * MGView: Should we use MGView instead of writing our own library? If not, should we use any parts of MGView?
   
====Meeting (1st August 2013)====

  * Status of Python code (Open PRs, etc)
  * Scene, Do we need add_visualization_frames method?
  * Scene, Use of isinstance in __init__ for checks.
  * Scene.display() for IPython and interpreter based visualizations.
  * Lights class.
  * Javascript testing framework discussion
  * Javascript API considerations
  * Use of Adam Leeper's JS code.
  * Timeline for remaining project.

====Meeting (25th July 2013)====

  * Discuss on lamdification of VisualizationFrame.transformation_matrix.( I am not sure how it got done).
  * Whether should we place generate_visualization_frame() in Scene or Shape class.
  * Discuss on milestones before midterm evaluations.
  * How to match animation time with real time (in Javascripts), getting seek to work.
  * tips on writing Sphinx documentation.
  * Discuss remaining issues in the conical pendulum example.
  * Review the conical pendulum JS code and talk about the Scene class API design.
  * Discuss Camera API and how it relates to three.js api.
  * JS testing frameworks.

====TODOs Before the midterm evals(as of 19th july 2013)====
 

 - <del>fix animation bug. (to be finished by this week)</del>

 - complete Shape tests: (to be finished by this week)
    *<del>Tests with name as optional args.</del>
    *<del>Tests for equality and __ne__</del>

Jason: I would just use "is" to make sure they are the same objects. It doesn't make a lot of sense to spend time writing `__eq__` and `__ne__` methods for these kinds of objects. So don't worry about that. Finishing the shape tests should then only take a short time.

 - Complete Tests for VFrame (to be finished by this week)
    * <del>tests for adding child frames(Scene Graph).</del>
    
 - <del>Complete tests for Scene. (to be finished by coming Monday)</del>
 - <del>Complete tests for Camera(Subclass for VFrame). (to be finished by coming Monday)</del>

 - Completely write Shape, VisualizationFrame,Scene, and Camera class.
 - write a test example for numerical evaluation of the module classes.

Jason: Tarun, I think that it is possible to finish these things in 40 to 50 hours of work now that you have a good foundation set (but if there are weird bugs it could take longer, be sure to focus on finishing things you know you can finish and ask for help on any hard bugs, etc). Writing the classes will probably take longer than you think (including full doc strings and sphinx docs) but I suspect you have much of it done for the Shape, VFrame, and Camera. The Scene class has been less thought out so be sure to put some API designs up early in the week and ask for review from the lists. So do your best to meet these goals without burning out, but even if you don't quite finish on time we are still in good shape to finish the project goals by the end of the summer.

===Meeting (July 11, 2013) ===


 1. pull three-pendulum-example at pydy_examples.

 2. merge test-shapes at pydy-viz.

 3. problem in tests VisualizationFrame : 
     *how to test symbolic output from VisualizationFrame.transform(..), comparing two symbolic arrays
     *Should we include generate_json method in VisualizationFrame().
     *any other method required, which is not in tests for now. 

 4. illustrative example:
    * unable to do numerical integration properly. getting NaN values in the result
    * some syntax error in transform method of VisualizationFrame, related to ndarray indexing.

 5. Scene class:
    * Discuss on all methods of Scene class, and their implementations

===Meeting (June 20, 2013)====

  * Review the spherical pendulum problem and discuss how to visualize it.
  * Continue to go over the API design.
  * Review and rework the time line to reflect the new API decisions.
  * Reminder about blog post.

====Meeting (June 13, 2013)====
  
  * Merge pull request for basic viz example
  * Continue reviewing Tarun's proposal and discuss API design

====Meeting (May 31 2013)====

  * Collect information on public wiki page (here)
  * Do an example 2D problem like the npendulum, maybe a mutli dof mass-spring damper problem.
  * Discuss the current proposal
  * Goal: 3D animations of sympy mechanics systems in the IPython notebook
  * Go over current resources
  * Where to get help (SymPy, IPython, WebGL, PyDy)