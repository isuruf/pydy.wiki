# Details
Date: Saturday, February 7, 2015  
Time: 18:00 UTC till 3:00 UTC (next day)  
Location: Everywhere  
Chat room: https://gitter.im/pydy/pydy  
Google Hangout Link: https://plus.google.com/hangouts/_/guwifhlj3usfu2xkfmkxcbkc7ma  
Etherpad: https://etherpad.mozilla.org/pydy-website-sprint

# Attendees
Please add your name, location, and time zone
## Davis/Sacramento (10:00 - 19:00 PST)
- Gilbert
- Jason

## Palo Alto (10:00 - 19:00 PST)
- Chris

## San Jose (10:00 - 19:00 PST)
- Luke

## Minneapolis (12:00 - 21:00 CT)
- Jim

## New Delhi (23:30 - 8:30 IST)
- Sahil
- Tarun

# Topic

Get with the modern times and make a nice looking website!

# Specific goals
- Move all content from the pydy.org Docuwiki site to a Sphinx (or other software) based GH pages hosted site: https://github.com/pydy/pydy.github.io. @hazelnusse
- Redirect pydy.org to new web site. @hazelnusse
- We need an example gallery like matplotlib, yt, sunpy, etc @jcrist @moorepants
  - Our examples are not very uniform, not do they probably all run. We need a common script to run or all in the notebook, i.e. some kind of structure for the examples. Maybe we can support two types: notebook based ones and script ones.
  - It would be awesome to have 3D JS animations for each example.
  - The examples should be able to run automatically so that we can make sure they work with each release.
- Setup a sexy theme for the new site. @tarzzz @sahilshekhawat
- We need a nice entry point for new visitors that are curious about using the software. And introductory guide or something. @tarzzz @sahilshekhawat
- Setup a blog or other place for periodic updates. @chrisdembia
- Get the online documentation back on readthedocs. @chrisdembia
- Add basic "prose" documentation for each package/module. @moorepants

# Notes
- (Jason) I don't think we should create anything new, just clean up all the existing stuff. I think we'll be suprised at how much we have to show off and it will make for a really nice site.
- (Jim) I vote we do everything in a notebook based format. These can be downloaded and run by the user, hosted at nbviewer or at Wakari, and are easily converted to html for our own local hosting. We also already have a pretty nifty tutorial in nbviewer form. The format of a notebook I think should be: System description with nice looking vector-graphic drawing (inkscape is great for making these), interspersed prose/well commented creation of system, solution using either Kane or Lagrange. Not everything will need a simulation, just getting the equations would be fine. Simulation ones should have pretty plots. We should also have some simple ones on working with vectors & sympy in general (or point to sympy docs?). For the "gallery" page, thumbnails of the vector-graphic of the system that act as a link to the notebook-page would be both pretty and informative. Thoughts?
  - (Jason) I like the idea of using all notebooks for uniformity but it's also nice not to use them sometime due to the overhead. I'd hate to turn people off to submitting an example because they don't want to use the notebook. I agree on the nice graphic. It is very difficult to understand these problems without a diagram. Yes, having examples with and without sim is good. But this begs the question: do these belong in the sympy docs or here? The thumbnails of the system is a great idea. I was even thinking we could use "thumbnails" of the 3D sims for them too. Updated: Acutally, maybe enforcing the notebook is fine. If someone prefers to write some scirpts, then they can just read them into the notebook. So making a notebook the requirement for an example seems fine to me. In fact, the pydy tutorial does this already. The notebook format can then be easily parsed and inserted into the web page.