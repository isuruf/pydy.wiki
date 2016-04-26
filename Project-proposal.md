PyDy, short for Python Dynamics, is a tool kit written in the Python programming language to enable the study of multibody dynamics. The goal is to have a modular framework and eventually a physics abstraction layer which utilizes a variety of backends that can provide the user with their desired workflow, including:

- Model specification
- Equations of motion generation
- Simulation
- Visualization
- Publication

Purpose of this project is to speed up the steps of equations of motion generation and simulation. Equations of motion generation is done at model building time (compile time) and simulation part is done in real time. (run time)

There are two workflows used in equations of motion generation and simulation. One way is to purely use numerics to derive the equations and simulate. Another is to derive the equations symbolically and then integrating the ODEs numerically for simulation. An advantage of this method is that deriving the equations symbolically is done at the compile time and therefore reduces computational costs at run time. Disadvantage is that symbolic expressions grow large rapidly as the model becomes complex and manipulating these symbolic equations becomes time consuming.

In the modelling process, a modeller would write symbolic code to create the model, check the symbolic model, evaluate the symbolic code numerically to validate the model, adjust the model and repeats the process. In order to ease the workflow of a modeller, it is important that symbolics are fast enough. For this step it is desirable to be able to compile the simulation code faster even though at runtime the simulation may be slower than what it should be in real-time. Therefore one objective would be speed up the symbolics code.

After the model has been created and validated, the model has to be evaluated numerically to simulate it. For this usually C code is generated, compiled with optimizations and then run to simulate the multi-body system. Complex models take hours or even days to compile with optimizations, but the speedup gained by compiling with optimizations compared to compiling with no optimizations is crucial to run the simulation in real time. Second objective of the project would be to look at methods that can optimize the generation the C code giving less amount of work for the compiler which would decrease the time taken for the compilation phase.