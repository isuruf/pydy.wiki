This wiki page will be used to collect information on developing 3D
visualization support for PyDy.

====Sub Categories====

  * [[projects:visualization:api]]
  * [[projects:visualization:timeline]]
  * [[projects:visualization:meetings]]
  * [[projects:visualization:TODOS]]
====Goals====

To write a module utilizing multibody dynamics workflow(PyDy), and IPython for visualization of motion of multibody systems.

To develop software that will allow easy and seamless visualization via the web browser of rigid body systems generated with SymPy Mechanics.

  - Three dimensional visualizations of rigid body systems rendered in a web browser loaded from the Python interpreter and inline 3D visualizations in the IPython notebook should be supported.
  - The in-browser visualizations should be modular with respect to SymPy mechanics (i.e. have a general input format for viz data that software other than SymPy Mechanics can utilize). Should be useful as a general viz system and not bound to sympy.physics.mechanics, but sympy.physics.mechanics will be our primary source for EoMs
  - Make use of in-browser technologies for cross platform uses and allow for easier sharing via the web
  - The software should allow a user familiar with SciPy workflow to easily use it (i.e. only needs python familiarity).


====Setting up phantom-jasmine on Travis====

 * install nodejs from package manager

 * install phantomjs from package manager

 * install npm from package manager

 * npm install phantom-jasmine

 * phantom-jasmine /path/to/the/html/file/in/tests

This should be able to do both locally and on Travis CI.

Jason did this:

<code>
$ sudo aptitude install nodejs npm phantomjs
$ sudo npm install -g phantom-jasmine
$ ln -s /usr/bin/nodejs /usr/bin/node
$ phantom-jasmine pydy_viz/static/js/SpecRunner.html 

/usr/local/lib/node_modules/phantom-jasmine/lib/index.js:15
  fs.exists(config, function(exists) {
     ^
TypeError: Object #<Object> has no method 'exists'
    at /usr/local/lib/node_modules/phantom-jasmine/lib/index.js:15:6
    at /usr/local/lib/node_modules/phantom-jasmine/lib/index.js:88:5
    at [object Object].<anonymous> (fs.js:123:5)
    at [object Object].emit (events.js:64:17)
    at fs.js:1190:12
    at Object.oncomplete (/usr/local/lib/node_modules/phantom-jasmine/node_modules/glob/node_modules/graceful-fs/graceful-fs.js:90:5)
</code>

Correct solution for Ubuntu install:

<code>
$ sudo apt-get install python-software-properties
$ sudo add-apt-repository ppa:chris-lea/node.js
$ sudo apt-get update
$ sudo apt-get install nodejs npm phantomjs
$ sudo npm install -g phantom-jasmine
$ sudo ln -s /usr/bin/nodejs /usr/bin/node
$ phantom-jasmine pydy_viz/static/js/SpecRunner.html
</code>

===The visualization===

  * Should have start/stop/pause
  * Should have a slider to control the animation by hand
  * Maybe should allow you to change initial conditions and model parameters (mass, inertia) and rerun simulation in the background.
  * Should play in realtime (or as close as possible) but allow you to increase/descrease the animation speeds.
  * Should have a full screen option.
  * Should display standalone in a browser if called from the python interpreter
  * Should display in an ipython notebook cell if called from the notebook
  * Should be able to save the video to a standard video file format

===Socket Server===

The interaction between the python side and the browser based javascript rendering
would take place with the help of a socket server.

A simple socket server would be set up should fullfill following requirements: 

  * when we send a GET to http://localhost:port/ it should return some content similar to our index.html. 
  * when we send a get request to http://localhost:port/data.json, it would simply send the data pulled from the file in saved_json_file in Scene class.
  * when we send a get request to some js libraries in the .pydy_viz folder, we should be directly able to do so with a call to http://localhost:port/static/canvas.js

So overall we have to create three conditions for server sending data, one for each of three conditions
mentioned above. I have started writing some tests for them in a PR, on PythonDynamics/pydy-viz repo.

====Examples of 2D animation in an IPython notebook====

  * http://www.moorepants.info/blog/npendulum.html This is a 2D animation of the n-pendulum that uses matplotlib to generate video files which are then embedded in the IPython notebook
  * http://jakevdp.github.io/blog/2013/05/12/embedding-matplotlib-animations/
  * jakevdp.github.io/blog/2013/05/19/a-javascript-viewer-for-matplotlib-animations/ This demonstrates how a javascript player can be created from matplotlib animations.
  * http://jakevdp.github.io/blog/2013/05/28/a-simple-animation-the-magic-triangle/

====Javascript Visualizations in IPython Noteobook====

  * IPython D3 mashup https://github.com/cschin/ipython_d3_mashup
  * http://bigsnarf.wordpress.com/2012/07/21/visualizing-bar-chart-data-using-ipython-notebook-with-d3-js/
  * http://mail.scipy.org/pipermail/ipython-dev/2013-March/011259.html
  * http://mail.scipy.org/pipermail/ipython-dev/2012-November/010589.html
  * https://github.com/RishiRamraj/seepymol
  * https://github.com/patrickfuller/imolecule

====WebGl used for dynamic systems====

  * http://adamleeper.com/simulation/index.html

====References for transformation matrices====

  * http://www.opengl-tutorial.org/beginners-tutorials/tutorial-3-matrices/#Transformation_matrices
  * https://github.com/hazelnusse/bicycle.model/blob/master/derivation/derivation.py#L40
  * https://github.com/hazelnusse/bicycle.model/blob/master/derivation/derivation.py#L229
  * https://github.com/hazelnusse/bicycle.model/blob/master/derivation/derivation.py#L342

====Javascript Libraries====

  * scene.js
  * canvas.js
  * three.js