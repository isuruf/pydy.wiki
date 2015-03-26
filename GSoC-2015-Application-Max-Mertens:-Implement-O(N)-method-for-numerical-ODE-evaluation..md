# Abstract
PyDy currently uses the LagrangesMethod and KanesMethod approaches to generate and solve the ODEs describing a dynamic mechanical system. However they have an evaluation time of O(N^3) depending on the system size (body number). The recursive Newton-Euler approach, presented by R. Featherstone, A. Jain and others, solves the ODEs in an evaluation time of O(N), which will induce a significant performance enhancement on PyDy.

# Personal information
Max Mertens, Weissenhorn, Germany

Mail: max.mail@dameweb.de; GitHub / IRC: jellysheep

Major: Electrical Engineering; Degree: Undergraduate

Expected graduation: Bachelor of Engineering, 2017

University of Ulm, Germany

# Content
For a few years I have been interested in physical simulations now, as I like the integration of mathematical and physical fields with information technology and modern computers.
I have never used PyDy before, but I like the object-oriented approach to describe physical systems as simple as if you would describe them in written text.
You can find the pull request I submitted to PyDy at [1].

In the last few years I have developed a physical simulation (see [2] & [3]). It covers collision detection using contact mechanics, and molecular dynamics based on gravity and the Lennard-Jones potential, using different Runge-Kutta integration methods. With this project I gained a lot of experience in physical simulations, also as I profiled and optimized the application to be as much efficient as possible.
Now I would like to give something back to the community who does such a good job and provides great tools, and would like to contribute to PyDy in your developer team. I am used to get familiar with foreign source code rapidly and would like to have worked on the PyDy project which has a real target group and the demand for extremely efficient simulations.

At this time I do not have a Jabber ID or a blog yet, but I will set these up as soon as possible, as a blog will be used to inform the PyDy developers about the project progress. I am used to ask questions and discuss details via email or using GitHub issues, though I do not mind moving to other media like IRC.

Currently I am a second-term undergraduate in Electrical Engineering with a personal focus on software engineering at the University of Ulm, Germany (UTC+01:00). My native language is German, though I like to communicate with mentors in English equally.

Before going to university I gathered a lot of software developing experience. I started 8 years ago programming self-built autonomously driving robots using C and C++, at the same time beginning to develop small Java and Flash/ActionScript applications. Since then I implemented numerous private projects, independently and in teams. Some of them I published as open source software (see [4]) as I like the idea of sharing, collaboratively developing and reusing code.

I am well experienced with 8 years of programming in C, C++, Flash/ActionScript and Java. I have also developed projects in Assembler, Python, web languages (CSS, JavaScript, Java Server Faces, HTML, PHP, SQL), and the .NET framework. I have implemented projects in the areas of robotics, games, science (prime numbers, physical simulations, GPGPU), low-level developing (library API design, image formats, custom kernel), image manipulation, web (website, chat application), user interfaces (screensavers, CAD), cross-compilation (ARM).

For several years I have maintained Arch Linux systems on desktops, tablets and a single-board computer, and also have maintained Arch User Repository packages.

For 4 years I have occasionally been working in the IT/CAD department of an international company. Independently, though in collaboration with the team, I have developed various standalone softwares and AutoCAD addons currently used by the engineering department and clients worldwide, and optimized existing software for speed, mainly in C#.NET.

In 2010 to 2012 as a high school student I attended lectures of Information Management and Corporate Communications at the Hochschule Neu-Ulm University of Applied Sciences with a total of 14 ECTS, to improve my knowledge in Java, Java Server Faces and SQL programming.

The most I like programming in object-oriented C/C++ to be lightweight and fast, and Java/Python to be flexible and modular, both developed on Linux but targeted at all major desktop platforms, under the Git revision control system.

I am looking forward to hearing from you, your feedback is much appreciated.
I would be very pleased working for PyDy in your development team.

Max Bastian Mertens


[1] https://github.com/pydy/pydy/pull/148

[2] https://github.com/jellysheep/spheresim/blob/SphereSim_v2_v3/Paper_Mertens_2013.pdf

[3] https://github.com/jellysheep/spheresim

[4] https://github.com/jellysheep


# Roadmap
Before coding starts I will study literature and existing code implementing the recursive ODE solving approach.
Then a first Python implementation will be developed in the PyDy codebase. This code will be tested and debugged to be stable.
The classes will be enhanced to provide a clean and stable interface similar to KanesMethod and LagrangesMethod classes; the code will be commented and last issues fixed.
Finally the new ODE solver will be profiled and compared to the currently existing systems, to provide an overview of how much speed improvement is gained by the new system.

# Schedule
In my first term that just finished I stopped all extracurricular activities to fully concentrate on studying and estimate how much work is to be done and how much leisure time is left. I worked a lot for university and finished my exams successfully, yet had a lot of spare time left which in this summer I can use to contribute to the PyDy project.

In the first 8 weeks I will have time to work about 20 hours per week. On July 18 the summer term will finish, afterwards I have to write 4 exams. In this time I will be able to work about 40 hours per week, which is beneficial for debugging and finishing the project.

From March 27 to April 12 I will be on vacations abroad, so I will only be able to reply messages every two or three days.

Preparation time (until May 25): read literature and inspect existing code about the recursive Newton-Euler ODE solving approach.

Weeks 22, 23 (May 25 to June 07): begin to develop the O(N) method implementation.

Weeks 24, 25 (June 08 to June 21): finish the implementation, begin to test.

Weeks 26, 27 (June 22 to July 05): debug and test the implementation to make it stable, discuss results with community.

Weeks 28, 29 (July 06 to July 12): clean up and comment the code to provide a clean and stable interface.

Weeks 30, 31 (July 13 to July 26): port examples or create new examples to use the new method.

Weeks 32, 33 (July 27 to August 09): test and profile the new method in terms of stability and performance, in comparison to existing methods.

Week 34 (August 10 to August 23): spare time in case of delays.