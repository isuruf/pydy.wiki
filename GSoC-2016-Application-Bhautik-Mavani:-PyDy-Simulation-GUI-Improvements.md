# About me
## Contact Information
**Name:**Bhautik Mavani<br/>
**University**: [Dhirubhai Ambani Institute of Information & Communication Technology, Gandhinagar](http://www.daiict.ac.in/)<br/>
**Email**: mavanibhautik@gmail.com<br/>
**Github**: [mvnnn](https://github.com/mvnnn)<br/>
**Blog** : [GSOC'16](http://pydybhautik.blogspot.in/2016/03/gsoc-2016.html)<br/>
**Time-zone**: UTC + 5:30

##Personal Background
I am a 3rd year undergraduate pursuing B.Tech. in Computer Science and Engineering at Dhirubhai Ambani Institute of Information & Communication Technology, India. i like to develop scalable website and web application.

# Programming details
## Platform details
I use Linux mint 17.3 "Rosa" as my primary work machine and **Atom** as my primary text editor because it's very promising new editor and provide a lot of new functionality.Sometimes I also use Sublime Text 3. I am very much familiar with Git and Github.

## Programming experience
I have 3-year programming experience in web developing and 2-year programming experience in python. I have done 3-month internship as a web developer and 1-month internship as a game developer. I had developed more then 6 web app and two website using HTML, CSS, javascript(es5 and es6), AngularJS, Jquery, BackboneJS, React, Bootstrap, materialize in Front-end and Django, NodeJS in Back-end using database MongoDB and Mysql. I am doing programming using python and java.I have done Data Analysis and Statistics course on coursera.

## Contribution to Sympy
I was introduced to Sympy in mid-January 2016,Since then I have been consistently contributing and learning from the great community. I have made total 16 Pull Requests to Sympy and Sympy_docs out of which 6 merged, 3 PR merged in mentor PR, 6 PR is open, 1 PR is closed. 
Here is a list of all more important PR the merged, open pull requests in chronological order.

* **(Merged)** [PR #10615](https://github.com/sympy/sympy/pull/10615) : I see that `eulerline` property is missing in Triangle so i add that in Triangle.

* **(Merged)** [PR #10664](https://github.com/sympy/sympy/pull/10664) : I fix `printing` mistake in `poly`.

* **(Merged)** [PR#10543](https://github.com/sympy/sympy/pull/10543) : I add `_eval_is_finite` in `zeta`.

* **(Merged)** [PR #10461](https://github.com/sympy/sympy/pull/10461) : That's more complicated issue.my PR is merged in [PR #10629](https://github.com/sympy/sympy/pull/10629).

* **(Merged)** [PR #10635](https://github.com/sympy/sympy/pull/10635) : I Solve boolean `Eq` evaluate problem.

* **(Merged)** [PR #10659](https://github.com/sympy/sympy/pull/10659) : I fix Boolean rowsList or colsList output issue in `matrix`.

### Contribution to sympy_doc

* **(Open)** [PR #19](https://github.com/sympy/sympy_doc/pull/19) : I read `releases.txt` file from Sympy 
server and add all version in `sphinxsidebarwrapper`. i also add `popup` menu for all version.

## Contribution to pydy
I was introduced to pydy in march 2016,Since then I have been consistently contributing and learning from the great community.Here is a list of all the merged,unmerged and rejected pull requests in chronological order.
* [PR #336](https://github.com/pydy/pydy/pull/336) : I added drop down using ```AccordionWidget```.

## Issue reported to pydy
* [PR #334](https://github.com/pydy/pydy/issues/334) : I notice that when we select Foil material option then it's can't display any object.


# The Project
## Overview
The basic idea of this project will be to make the pythreejs library as a new backend 
and add new features in PyDy visualization web app. Pythreejs is Interactive 3d graphics for the Jupyter notebook, using Three.js from IPython widgets. I will add more functionality in current GUI. currently, in Pydy light, scene, camera, shapes, visualization_ frame already implemented so i need to focus on making interactive GUI using this thing. I will also add some new functionality in viz code. I will make responsive and mobile supported UI. I will add test cases in viz and write documentation for new implementation.

## Why this project?

I like to do animation. I develop game using javascript mvc framework cocos2d and phaser. I develop mario type game during my one month internship. I also good knowledge of mechanics and mathematics. I also familiar with sympy.


## Implementation details
First, I focus on implement new pythreejs backend in pydy. We can add to affect the pythreejs state totally on the client side, it may be best to use the widget infrastructure and jslink to hook things that will change state on the client side with pythreejs state. example, if we write a widget that sweeps through a range of values, totally on the client side, then we can hook the values to the state of the pythreejs object. 

I will add this functionality in GUI :

1) Add light button: add multiple lights in GUI. The user can add more than one light multi-angle light , the user can change the position of light. Currently, the user can’t change position light and light is at a constant position in universal coordinates. I use point light which is already pydy have. I add this button in the sidebar.

2) Add camera button : add multiple cameras in UI. currently, the user can’t add more than one camera. I add this option so that user can set camera or viewpoint to scene. more useful in animation. Currently, pydy have orthographic camera so I directly use this for add multiple cameras in GUI. I add this button in sidebar.

3) Material file upload button : Currently, Pydy has some of the predefined material.
 I add one button for file upload option so user can  change material of object to upload .JPEG file. I add this button in sidebar.

4) Deformable objects : I would add linear and torsional springs deformation for object.so that user can deform object and can make objects very easily that are hard to make.for this ill implement some methods and null objects.user can use this objects like simple objects.
i.e. twist(object, strength),here twist will give twist deformation in object that is passed as parameter and also how many users want deformation .

5) Add basic shapes : Add more shapes .i.e, Diamond, triangle, spiral, square, spring shapes.etc.For this, I will add related functions.

6) Add backgrounds button : User can add background.this will make rendering more interesting and real like. For the background I'll implement a button through which user can upload image file to set as background.background will render each time.
7) Export the visualization :  I add ability to export the visualization so that we can include it in a web page  so we can use this in future example gallery on pydy.org.user can save animation too. For that, I'll need to implement a function. Which will generate output file of format of .gif.
 I.e. save_viz(scene) this will give .gif or other video format and this takes whole scene as its argument

8) Add function to GUI : Currently, pydy have option for change initial conditions and constants but it does not have to ability to include variable function so I will add ability to include functions as inputs to the specified coordinates in the GUI, for example, set a force to be 5 * sin(0.9 * t).
 I.e. implement a function which will change argument given to object . change_arg(function, object) which will give args applied to an object according to a function.

9) Show display rate : I’ll implement a function which will show fps and display rate of ongoing animation.display rate/fps can be shown in one of the corner or in another box as well. 
I.e. fps() which will display a frame being rendered in animation

10) Improve visualize : I add ability to visualize vectors with arrows and show the labels of bodies.

11) Remove All button : Remove all objects on frame using “_removeAll” function.this will clear entire scene with only one click.

12) Save/load simulations: save scene and load scene from json file using “getbasepath”, “getfileextension”, “getQuerystring”, “loadScene”, “loadSimulation” function. 
I.e. load_simulation(.json file), save_simulation(scene) both functions are used accordingly to load and save scene from /to json file

13) Display graphs : This graph shows the generalized coordinates, speeds, and other outputs as a function of time in the GUI.

14) Rotate object : Implement function “Rotate object” so user can rotate individual object. “scale object” can scale individual object. this functionality change object's coordinate orientation in world coordinates w.r.t. origin and X,Y Z-axis. I add this option in sidebar with every object and I display rotational arrows for the coordinates.
I.e rotate(object) which will rotate the object which is passed through its argument

15)Import objects from CAD files: Currently user can’t import .iges file or another CAD file into scene, but via this user can import and load simulation from .iges file or any CAD file.For this, I will implement a function or method.
I.e. load_CAD(CAD file) this function will take CAD file as its argument and load the scene from it .




## Timeline:
I have no other plans for this summer and I am quite sure that I'll be able to give 45-55 hours a week for the project. I am familiar with pydy, sympy codebase and development workflow. My collage vacation starts date is 5th may so I will start to work on the project from 10th may. My classes at my University start in August but that won't be an issue. I'll be working with same pace. I'll be writing tests and documentation along with implementation.

22 Apr - 22 May: Community Bonding Period. Discuss more about the project with mentors, know the community, solve some bugs and learn more about pythreejs.

23 May - 29 May : 
Goal : Implement pythreejs backend
I will start to implement pythreejs backend. I will add some functionality in trajectory_link file. 

30 May - 5 June : 
	Goal : Replace display_ipython to display_pythreejs
	I will replace display_ipython. Makes all necessary changes in scene.py file.

6 June - 12 June :
Goal : Change code of pydy
I will change the example code which is dependent on pythreejs.

13 June - 19 June :
	Goal : Complete implementation of pythreejs backend
Making the necessary changes to ensure everything continues to work in pydy.

20 June - 26 June :  Mid term evaluation
Goal : Add test suits
Currently, Pydy have no test suit for widgets so I will Implement test suit for	widgets.

27 June - 3 July :
	Goal : Implement [1], [2], [3], [6]

4 July - 10 July :
	Goal : Implement [4], [5]

11 July - 17 July : 
	Goal : Implement [7], [8]

18 July - 24 July : 
	Goal : Implement [9], [10], [11], [12]

25 July - 31 July :
	Goal : Implement [13],[14],[15]

1 August - 7 August : 
	Goal : Add documentation, Add test suits,
Implementing a more complete test suite for new implementation. Finish writing documentations for new implementation. I will try to make a responsive and mobile supported UI.

8 August - 14 August : 
	Goal : Bug fix
I will fix the bugs and improve GUI.

15 August - 23 August : Final week. Document the code properly after duly cleaning the code.

### My projects
Cyberoam: Tools : Python2.7, BeautifulSoup
once you login it's proceed auto-login each time intervals and show how many data you used if any error happen then it will notify you. if you shutdown your computer then the application will log you out automatically.


Sublime-text-plugin : Tools : Python3.5
you can run your code or submit your code using Sublime Text 3 on online programming contest site.


dawebsite : Tools : React, Material-UI, Javascript(es6)
That's my college website project for teacher. Teacher can update marks, discussion forum, see student submission, gitter type chat with student.etc.


Library: Tools : Django
This is a Django app which is basically a E-library or a online bookstore.In this app you can view books of different sections and you can add books also if you are a registered user 

### Post GSoC
I will continue my contribution to PyDy even after GSoC. My desire is to become one of the mentors in the next GSoC. Though I may not do a great job, I can actively participate in testing part of the Software, that is I try my max to solve the bugs which can be solved with my level of knowledge.


### References
* https://github.com/jovyan/pythreejs/blob/master/examples/Examples.ipynb
* https://github.com/pydy/pydy/pull/297/files
* http://doc.sagemath.org/html/en/tutorial/index.html
* https://github.com/jovyan/pythreejs
