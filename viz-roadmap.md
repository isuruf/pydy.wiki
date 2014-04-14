This page is created to mark the roadmap for `pydy.viz` sub-module.

1. IPython Integration
    - We should be able to visualize in the output cell of IPython notebooks.
    - UI integrated with IPython should be able to change the simulation parameters using (buttons,sliders etc.), and then rerun the simualations.
2. Generic Visualization Viewer
    - A Generic browser based viewer for dynamic engines(MG, pydy, etc.)
    - The viewer should be able to parse the simulation data independently of the dynamics engine with which the data is generated.
    - we should be able to generate static files in the visualizer so that they can be posted on static websites(pydy gallery etc.)

3. A Gallery for pydy examples
    - add visualization code to all those `pydy.examples`, which support visualization.
    - Add a gallery on the wiki, with automated generation of static files from the `pydy.examples`.
    - Automated doc tests for benchmark problems included in `pydy.examples`.
    - Writing a specification for the workflow involved in writing pydy examples and testing benchmark problems.

4. JS Numerical Integrator
    - In case simulations of complex systems are running real slow(we don't know that yet), such that they are unable to support realtime animations, we can move ahead to create our own javascript integrator, which is possible fast enough for generating numerical data and the data can be rendered in realtime, or nearly realtime.