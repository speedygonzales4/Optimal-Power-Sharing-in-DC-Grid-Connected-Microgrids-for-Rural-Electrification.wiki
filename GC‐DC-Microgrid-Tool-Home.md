# Overview of the Program Architecture

The proposed GC-DCMG optimal power sharing framework is organized into a set of key functional stages that interact to perform optimal power flow and energy management in a grid-connected DC microgrid. The workflow begins with test case selection and execution, where predefined systems are initialized. This is followed by system initialization, which defines network topology, generation, storage, and load parameters. Next, input data processing incorporates time-varying PV generation and load demand profiles. The core of the framework is the optimization engine, which performs 24-hour optimal power flow using a constrained nonlinear solver, integrating objective functions, system constraints, and decision variable handling. Finally, the results are passed to the post-processing and reporting stage, where system performance is visualized through plots and summarized in tables. These stages collectively enable a modular, scalable, and flexible platform for analyzing power sharing and loss minimization in grid-connected DC microgrids.


<img width="1356" height="612" alt="Architecture diagram" src="https://github.com/user-attachments/assets/7a907cdf-c97f-4b51-a8d7-c685125b0fbe" />


The image above shows the modular system architecture of the GC-DCMG optimal power sharing framework, outlining the workflow from test case execution and data processing through optimization to final result visualization and reporting.


<img width="665" height="1208" alt="image" src="https://github.com/user-attachments/assets/2b89e381-22cb-48c4-9dc9-c8281675c00a" />


The above flowchart shows the step-by-step optimal power sharing process, from node classification and feasibility checks to optimal power flow solution, dispatch scheduling, and result generation in a grid-connected DC microgrid.

