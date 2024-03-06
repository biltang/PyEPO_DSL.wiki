Notes:
1. Must pip install PyEPO to use some of the code that uses PyEPO
2. Changes in dsl branch
3. dsl code in pkg/pyepo/func/dsl.py
4. functions to run icml simulations in simulation_test
5. simple example of setting up optimization model, linear regression, and training loop function for reproducing icml simulation in simulation_test/dsl_icml_model.py
6. Notebook testing code in notebooks/dsl_icml_numerical_reproduce.ipynb file (at the very end where there are section headers DSL/SPO, everything before is to verify the .py files work as intended)

Reproducing icml code
* dsl_icml_reproduce.py - programmatically runs an experiment for a given set of configurations. It relies on data already existing and the following files
   * simulation_test/dsl_icml_data.py - generates data
   * simulation_test/dsl_icml_model.py - contains optimization model icmlCondLinOptModel and icmlCondLinOptModel_gurobi and simple pytorch linear regression example.

Reproducing shortest path experiment
* pyepo_shortest_path_reproduce.py - programmatically runs an experiment for a given set of configurations. It relies on data already existing and the following files
   * simulation_test/shortest_path_reproduce/pyepo_shortest_path_data.py - generates data
   * simulation_test/pyepo_shortest_path_model.py - gurobi shortest path and simple pytorch linear regression model