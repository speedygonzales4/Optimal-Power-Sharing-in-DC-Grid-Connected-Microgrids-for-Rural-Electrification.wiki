# Overview of the Program Architecture

The proposed GC-DCMG optimal power sharing framework is organized into a set of key functional stages that interact to perform optimal power flow and energy management in a grid-connected DC microgrid. The workflow begins with test case selection and execution, where predefined systems are initialized. This is followed by system initialization, which defines network topology, generation, storage, and load parameters. Next, input data processing incorporates time-varying PV generation and load demand profiles. The core of the framework is the optimization engine, which performs 24-hour optimal power flow using a constrained nonlinear solver, integrating objective functions, system constraints, and decision variable handling. Finally, the results are passed to the post-processing and reporting stage, where system performance is visualized through plots and summarized in tables. These stages collectively enable a modular, scalable, and flexible platform for analyzing power sharing and loss minimization in grid-connected DC microgrids.


<img width="1300" height="612" alt="Architecture diagram" src="https://github.com/user-attachments/assets/7a907cdf-c97f-4b51-a8d7-c685125b0fbe" />


The image above shows the modular system architecture of the GC-DCMG optimal power sharing framework, outlining the workflow from test case execution and data processing through optimization to final result visualization and reporting.


<img width="665" height="1208" alt="image" src="https://github.com/user-attachments/assets/ac6f0429-4546-4c56-a730-1d5951fc260d" />


The above flowchart shows the step-by-step optimal power sharing process, from node classification and feasibility checks to optimal power flow solution, dispatch scheduling, and result generation in a grid-connected DC microgrid.

## Test Case Selection and Execution
This stage is managed by the run_tc1.m, run_tc2.m, and run_tc3.m functions, which serve as the main entry points of the framework. Each function selects a predefined microgrid configuration, initializes simulation parameters, loads input profiles, and orchestrates the full execution pipeline by calling the system initialization and optimization routines.

## System Initialization
This stage is implemented through build_tc1_7bus.m, build_tc2_14bus.m, and build_tc3_20bus.m, which construct the DC microgrid model for each test case. These functions define the network topology, including buses, line resistances, generation capacities, battery storage parameters, and load distributions. For the IEEE-based test case, case14_dc_modified.m adapts the standard AC system into a DC-compatible format by removing reactive components and adjusting line parameters.

## Input Data Processing
This stage is handled by read_pv_and_load_csv.m, which imports time-series PV generation and load demand data from external files from the [NREL](https://data.nlr.gov/submissions/79) and [NSRDB](https://nsrdb.nlr.gov/data-viewer) websites. The function processes raw data into normalized hourly profiles, ensures consistent time intervals, and prepares the inputs for the OPF formulation. This allows the framework to simulate realistic, time-varying operating conditions.

## Optimization Engine
This is the core computational stage, driven by solve_opf_24h.m, which performs a sequential 24-hour simulation. At each time step, it calls solve_opf_hour_fmincon, which formulates and solves a constrained nonlinear optimization problem using [MATLAB's fmincon solver](https://www.mathworks.com/help/optim/ug/fmincon.html). Supporting functions include:
* opf_index.m, which organizes and maps decision variables (e.g., voltages, power flows, battery power, SOC)
* opf_objective.m, which defines the objective function, including distribution and converter losses
* opf_constraints.m, which enforces system constraints such as power balance, voltage limits, and battery dynamics
* opf_unpack.m, which extracts and structures the optimized results for further use

Together, these functions enable optimal power sharing, ensuring efficient dispatch of generation, storage, and grid interaction.

## Post-Processing and Reporting
This stage is implemented using plot_testcase_figures.m and generate_tables.m, which analyze and present the results of the optimization. The plotting function visualizes key system metrics such as PV vs load profiles, power dispatch, losses, and grid exchange over time. The table generation function organizes node-level and system-level results into structured formats, providing clear insights into system performance and enabling comparison across test cases.
