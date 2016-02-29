GSoC 2016 Application Instructions
==================================

Things to do
------------

* Join the `PyDy mailing list <https://groups.google.com/forum/#!forum/pydy>`_
  and introduce yourself. Not only do we get to know you, but you can use the
  mailing list to get feedback on project ideas and get help as you start
  working with the code base.

* Write and submit a proposal to the Google Summer of Code website
  (https://summerofcode.withgoogle.com). Please draft your project proposal on
  our wiki (https://github.com/pydy/pydy/wiki/). This is required, so we will
  help you proofread it and provide feedback. See the section below for how to
  name and link to your application so we can easily find it.  You may take a
  look at the old applications to see how they did things, links to pages
  containing old applications can be found on the wiki main page.

* You will need to create an account on GitHub and send a patch to a PyDy
  related project. See below.

* If you need help with anything, ask on the `PyDy mailing list
  <https://groups.google.com/forum/#!forum/pydy>`_ or Gitter
  (https://gitter.im/pydy/pydy) (don't be afraid if you don't know Git for
  example. We'll teach you everything that is needed, the only required thing
  from you is enthusiasm and willingness to learn new things).

Writing your proposal
---------------------

To be considered, a GSoC application must have a written proposal submitted to
https://summerofcode.withgoogle.com.

Please start a wiki page to work on your proposal at
https://github.com/pydy/pydy/wiki/. If you add your proposal there, we will
help you edit it and provide feedback (though understand that we will not help
you write it). Then add your application to our list of
https://github.com/pydy/pydy/wiki/Google-Summer-of-Code#2016. To maintain a
consistent naming scheme, title your application: ``"GSoC 2015 Application
<Your Name>: <Project Name>"``. Old applications can be found either through
the links on the main page of the wiki or by searching the wiki.

Please be aware of how PyDy's codebase exists. A significant portion of the
code resides "within" the SymPy codebase, generally all the code relating to
symbolics.  PyDy relies on SymPy in order to function. However, we also have a
significant amount of code which isn't related to symbolics, including
numerical or visualization code. When you're writing your proposal, you should
consider whether your work will go under SymPy's or PyDy's domain. Just talk to
us on the mailing list if you have any questions: the more interaction we get
with you, the better!

Note that your final application must be submitted at
https://summerofcode.withgoogle.com, so do not worry about the formatting of
your application on the wiki, as you will have to reformat it there. You should
not be too concerned with the formatting in the Google website either, as we
understand that the text editor there is not the best for making things look
nice formatting-wise. We are more concerned with the content of your
application, and that it is readable.

You may be able to get equivalent formatting in the Goole site from the wiki by
copying the webpage contents or messing with the HTML source, but you shouldn't
worry about it too much.

Here is a recommended template for your proposal:

[[GSoC-2016-Student-Application-Template]]

Patch requirement
-----------------

In addition to the written proposal, we require every GSoC applicant to write a
patch and get it pushed into our codebase. To do this:

* Set up your platform to develop with SymPy and PyDy. We follow SymPy's
  approach for development. Check out
  https://github.com/sympy/sympy/wiki/introduction-to-contributing to get
  started. Make sure to setup your development environment. Lastly, be sure to
  read the development instructions in the PyDy README to setup PyDy.

* Create an account at GitHub and fork SymPy and PyDy
  (https://github.com/sympy/sympy & https://github.com/pydy/pydy).

* Find something in PyDy that doesn't work or needs improvement and send us a
  git patch fixing it. If you need inspiration, feel free to fix any issue from
  our `easy to fix issues list
  <https://github.com/pydy/pydy/issues?q=is%3Aopen+is%3Aissue+label%3A%22easy+to+fix%22>`_.
  Aside from the issues, search for ``FIXME`` or ``TODO`` in the code. You can
  grep from the command line with ``git grep "TODO"`` . You could also search
  for NotImplementedErrors and XFAILs).  You could also play with PyDy and find
  something that needs fixing or that could be implemented, and do it.

* Your patch must be code-related, not documentation. If your project will use
  a language other than Python (e.g., JavaScript), you should submit patches
  that use that language as well, so that we know that you know you are
  proficient in that language. **However, for the patch requirement to be
  fulfilled, you must have at least one patch in the PyDy code (or related
  SymPy code) itself.**

* Report success on the PyDy email list.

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

* Note that because we may be slow to review the pull requests, you do not have
  to have your request merged by the application deadline (though you should
  try to do it if you can!). But you do need to at least have one submitted by
  then. We will give priority to reviewing requests that are needed to satisfy
  patch requirements.  It is up to you to respond to our feedback in a timely
  enough manner so that your patch gets merged before the acceptance deadline.

* Note that you will applying to either SymPy or the PSF, and maybe even both.
  Please ask on the mailing list what you should do well ahead of time.

Students may also wish to read the more comprehensive `GSoC Student Guide
<http://en.flossmanuals.net/GSoCStudentGuide/>`_, which includes a lot of tips
about how to be awesome at GSoC.

Template adapted from our good friends at SymPy (`SymPy
<https://github.com/sympy/sympy/wiki/GSoC-2016-Application-Template>`_).
