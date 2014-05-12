The main focus is to create an API to help communicate between the Python side and the UI(Generic dynamics visualizer) via the IPython Kernel.

The module will act as a bridge between Visualizer and the backend. It should be able to spontaneously communicate date from the visualizer to the backend, handle all the calculations/numerical evaluations, and return the data to frontend(visualizer) for carrying out animations.

The module should be able to:
  - Receive modified parameters(lengths, shapes etc.) of the visualization objects, and modify/save the JSON object which is created in the backend.

  - Receive the modified parameters(from the dynamics point of view), rerun the simulations, and present/visualize the results from the new simulations.

  - Interact with `pydy.code_gen` to provide/generate the simulation data for visualizations.


