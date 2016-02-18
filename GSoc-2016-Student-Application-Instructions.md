GSoC 2016 Application Instructions
==================================

**(The page is bot complete. Changes may be required.)**

Things to do
------------

* Join the `PyDy mailing list
  <https://groups.google.com/forum/#!forum/pydy>`_ and introduce yourself.  Not only
  do we get to know you, but you can use the mailing list to get feedback on
  project ideas and get help as you start working with the code base.

* Write and submit a proposal to the Google Summer of Code website 
  (http://www.google-melange.com). Please draft your project proposal on our wiki
  (https://github.com/pydy/pydy/wiki/).  This is required, so we 
  will help you proofread it and provide feedback. See the section
  below for how to name and link to your application so we can easily find it.
  You may take a look at the old applications to see how they did things,
  links to pages containing old applications can be found on the wiki main
  page.

* You will need to create an account on GitHub and send a patch to a PyDy related project.  See below.

* If you need help with anything, ask on the `PyDy mailing list
  <https://groups.google.com/forum/#!forum/pydy>`_ or Gitter
  (https://gitter.im/pydy/pydy) (don't be afraid if you don't
  know git for example. We'll teach you everything that is needed, the only
  required thing from you is enthusiasm and willingness to learn new things).


Writing your proposal
---------------------

To be considered, a GSoC application must have a written proposal submitted to
http://www.google-melange.com/.

Please start a wiki page to work on your proposal at
https://github.com/pydy/pydy/wiki/.  If you add your proposal there, we will
help you edit it and provide feedback (though understand that we will not help
you write it).  Then add your application to our list of
[[GSoC 2015 Current Applications]].  To maintain a consistent naming
scheme, title your application: "GSoC 2015 Application <Your Name>: <Project
Name>".  Old applications can be found either through the links on the main
page of the wiki or by browsing through [[??]].

Please be aware of how PyDy's codebase exists. A significant portion of the code
resides "within" the SymPy codebase, generally all the code relating to symbolics.
PyDy relies on SymPy in order to function. However, we also have a significant
amount of code which isn't related to symbolics, including numerical or
visualization code. When you're writing your proposal, you should consider whether
your work will go under SymPy's or PyDy's domain. Just talk to us on the mailing
list if you have any questions: the more interaction we get with you, the better!

Note that your final application must be submitted at
http://www.google-melange.com/, so do not worry about the formatting of your
application on the wiki, as you will have to reformat it there.  You should
not be too concerned with the formatting in Melange either, as we understand
that the text editor there is not the best for making things look nice
formatting-wise.  We are more concerned with the content of your application,
and that it is readable.

You may be able to get equivalent formatting in Melange from the wiki by
copying the webpage contents or messing with the HTML source, but you
shouldn't worry about it too much.

Here is a recommended template for your proposal:

[[GSoC-2015-Student-Application-Template]]


Patch requirement
-----------------

In addition to the written proposal, we require every GSoC applicant to write a
patch and get it pushed into our current master. To do this:

* Set up your platform to develop with SymPy and PyDy (install git, clone
  https://github.com/sympy/sympy.git & https://github.com/pydy/pydy.git, 
  execute tests). We follow SymPy's approach for development, and their page
  [[https://github.com/sympy/sympy/wiki/Development-workflow]] will walk you
  through setting up git and lays out our preferred way of development.

* Create an account at GitHub and fork SymPy and PyDy
  (https://github.com/sympy/sympy & https://github.com/pydy/pydy).

* Find something in PyDy that doesn't work or needs improvement and send us a
  git patch fixing it. If you need inspiration, feel free to fix any issue
  from our `easy to fix issues list
  <https://github.com/pydy/pydy/issues?q=is%3Aopen+is%3Aissue+label%3A%22easy+to+fix%22>`_. Aside from
  the issues, search for ``FIXME`` or ``TODO`` in the code. You can grep from
  the command line with ``git grep "TODO"`` . You could also search for
  NotImplementedErrors and XFAILs).  You could also play with PyDy and find
  something that needs fixing or that could be implemented, and do it.

* Your patch must be code-related, not documentation. If your project will use
  a language other than Python (e.g., JavaScript), you should submit patches
  that use that language as well, so that we know that you know you are
  proficient in that language. **However, for the patch requirement to be
  fulfilled, you must have at least one patch in the PyDy code (or related SymPy code) itself.**

* Report success on the PyDy list

* Publish your patch for peer review by creating a pull request on GitHub.
  You must submit a patch that is successfully reviewed and pushed in to be
  accepted. We do not consider applications without patches. This shows us that
  you know Python and that you are able to interact with the community.
  Furthermore, your patch must go through a GitHub pull request (as opposed to
  a patch file on an issue, for example), as this is not only the easiest way
  for us to review your code, but is also what we expect from a student working
  on a GSoC project.

* **In your application, please provide a brief summary of your contributions to
  PyDy so far, including unmerged work. At least one link to a merged pull
  request proving that you satisfied the patch requirement.**

* Note that because we may be slow to review the pull requests, you do not
  have to have your request merged by the application deadline (though you
  should try to do it if you can!).  But you do need to at least have one
  submitted by then.  We will give priority to reviewing requests that are
  needed to satisfy patch requirements.  It is up to you to respond to our
  feedback in a timely enough manner so that your patch gets merged before the
  acceptance deadline.


Tips for Students (from `Python Software Foundation <https://wiki.python.org/moin/SummerOfCode/2015>`_)
-------------------------------------------------------------------------------------------------------

Here's 7 steps to help you get started.

#. **Choose an organization to work with.**  Python has a lot of sub-projects (over 20 in 2014!), so this can be hard.  See "[[https://wiki.python.org/moin/SummerOfCode/FAQ#How_do_I_choose_a_project_or_a_sub-org.3F|How do I choose a project or a sub-org?]]"  if you need help.  You can try out the next steps with more than one org and make your decision once you get to know them, too!
#. **Start communicating with the developers.** Join the mailing list, IRC channel, or any other communication channels the developers use.  Listen, get to know the people involved, and ask questions.
      * If you want to make the best first impression, DO NOT start emails with "Dear Sir."  Python has many mentors who are female and/or prefer other forms of address.  Try "Dear developers" or "Dear mentors" if  you're sending a general email, or use whatever name they use on their email if you're addressing a specific person.  Culturally speaking, first names or chosen nicknames are fine for most open source projects.
#. **Set up your own development environment.**
#. **Find some beginner-friendly bugs and try to fix them.**  Many projects have these tagged as "easy" "bite-size" or "beginner-friendly"
      * Note that if you apply as a student with the PSF you will be asked to submit a code sample, generally code related to your project.  A few fixed bugs with code accepted upstream will make your application look great!
      * Having trouble figuring out which bugs are beginner-friendly?  Send an email to the project mailing list saying something like "Hi, I'm a student developer interested in getting some open source experience and I was wondering if anyone could suggest some bugs that are suitable for a beginner in this project?"
      * Some projects have beginner-friendly "bite-sized" bugs listed in the OpenHatch search engine, found here: http://openhatch.org/search/
#. **Find bugs and report them.** Hopefully you won't encounter too many, but it's always a good idea to get familiar with your project's bug reporting process.
#. **Help with documentation.**  As a beginner in your project, you're going to see things that are confusing that more experienced developers may not notice.  Take advantage of your beginner mindset and make sure to document anything you think is missing!
#. **Help others.** This is a great idea for a lot of reasons: explaining things can help you learn them better, demonstrating your skills as a good community member can make you more memorable when your mentors have to choose candidates, and being helpful makes your community a better place!

Not sure which projects will be participating in 2015?  Well, neither are we!  Many orgs won't decide until they can get commitment from mentors, and often mentors don't know their schedules until closer to the start of the GSoC period.  But you can take a look at [[https://wiki.python.org/moin/SummerOfCode/2014|the list of organizations who participated in 2014]] or [[https://wiki.python.org/moin/SummerOfCode|previous years]] to get an idea of what projects might be participating.  If you're interested in a Python-based project that hasn't participated in GSoC in the past, feel free to tell them to get in touch with Terri and the other org admins to learn more about participating in 2015.  They can reach all the org admins at the following email alias: soc2015-general-owner(at)python.org

More information about writing your application will be available here closer to the start of the student application period.

* Python has a short Frequently Asked Questions lists that can be found in SummerOfCode/FrequentlyAskedQuestions

* Students may also wish to read the more comprehensive [[http://en.flossmanuals.net/GSoCStudentGuide/|GSoC Student Guide]], which includes a lot of tips about how to be awesome at GSoC.




Template adapted from our good friends at SymPy (`SymPy <https://github.com/sympy/sympy/wiki/GSoC-2015-Application-Template>`_).