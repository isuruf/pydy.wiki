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

I add this functionality in GUI ::

1) add light button: add multiple light in GUI. User can add more than one light multi angle light , user can change position of light. Currently,user can’t change position light and light is at constant position in universal coordinates.

2) add camera button : add multiple camera in UI. currently user can’t add more than one camera. I add this option so that user can set camera or viewpoint to scene. more useful in animation. Currently, pydy have one type of orthographic camera so i directly use this for add multiple camera in GUI.

3) Material file upload button : Currently, Pydy have some of predefined material.
 I add one button for file upload option so user can  change material of object to upload JPEG file.

4) Remove All button : Remove all objects on frame using “_removeAll” function.

5 ) Save Scene button and load scene button: save scene and load scene from json file using “getbasepath”, “getfileextention”, “getQuerystring”, “loadScene”, “loadSimulation” function

6) Rotate object : Implement function “Rotate object” so user can rotate individual object. “scale object” can scale individual object. this functionality change object's coordinate orientation in world coordinate w.r.t. origin and X,Y Z-axis. I add this option in sidebar with every object.
(TODO)

##Timeline:
I have no other plans for this summer and I am quite sure that I'll be able to give 45-55 hours a week for the project. I am familiar with pydy codebase and development workflow. My classes starts in August but that won't be an issue as it will be beginning of the semester and academics load will be less and I'll be working with same pace. I'll be writing tests and documentation along with implementation.

22 Apr - 22 May: Community Bonding Period. Discuss more about the project with mentors, know the community.

23 May - 29 May : 

30 May - 5 June : 

6 June - 12 June :

13 June - 19 June :

20 June - 26 June :  Mid term evaluation

27 June - 3 July :

4 July - 10 July :

11 July - 17 July : 

18 July - 24 July :  

25 July - 31 July : 

1 August - 7 August : Making the necessary changes to ensure everything continues to work in pydy. Implementing a more complete test suite for pydy GUI.

8 August - 14 August : Write documentation.

15 August - 23 August: Final week. clean code. add comments in code.