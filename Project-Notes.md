Notes:
1. Must pip install PyEPO to use some of the code that uses PyEPO
2. Changes in dsl branch
3. dsl code in pkg/pyepo/func/dsl.py
4. functions to run icml simulations in simulation_test
5. simple example of setting up optimization model, linear regression, and training loop function for reproducing icml simulation in simulation_test/dsl_icml_model.py
6. Best example of notebook code for an end to end example of running dsl/PyEPO SPO code can be found in in notebooks/dsl_icml_numerical_reproduce.ipynb file
   * notebooks/03 Training and Testing.ipynb also contains examples of running other loss functions
   * notebooks/dsl_icml_numerical_test.ipynb contains notebook examples verifying functions probably work for reproducing icml examples
7. Examples of data simulated to run results can be found in data/simulation for icml and shortest path examples.

## Reproducing icml code
* dsl_icml_reproduce.py - programmatically runs an experiment for a given set of configurations. It relies on data already existing and the following files
   * simulation_test/dsl_icml_data.py - generates data
   * simulation_test/dsl_icml_model.py - contains optimization model icmlCondLinOptModel and icmlCondLinOptModel_gurobi and simple pytorch linear regression example.

## Reproducing shortest path experiment
* pyepo_shortest_path_reproduce.py - programmatically runs an experiment for a given set of configurations. It relies on data already existing and the following files
   * simulation_test/shortest_path_reproduce/pyepo_shortest_path_data.py - generates data
   * simulation_test/pyepo_shortest_path_model.py - gurobi shortest path and simple pytorch linear regression model

# Other notes
* if there are dependency problems, simulation_test/requirement.txt or simulation_test/environment.yml contain python packages I've used so far for producing results
* The main files for reproducing results (dsl_icml_reproduce.py, pyepo_shortest_path_reproduce.py) rely heavily on hydra package for managing configs (found in config/ folder) and mlflow for tracking experiment results (something I'm trying out). These things are not strictly necessary and can be safely ignored. The main files needed to run things are really the sub files. If there are any issues running/importing the subfiles, python probably does not recognize the file paths and it needs to be manually added at runtime in your python or notebook script.