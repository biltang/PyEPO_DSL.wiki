Loss Function Hyperparameters
- finite_diff_sch: [C, B]
- h_exp: [-0.2, -0.25, -0.33, -0.5, -1]  
- h_schedule: [True, False] 


Model Hyperparameters
- epochs: [30, 50]
- lr
- lr_scheduler: [True, False]
- momentum? (Not implemented)
- early_stopping?
- initialization

Other
- multiple random initializations (Not implemented)
- weight initialization from MSE model 
- weighted combination of SPO and DSL (Not implemented)

# Suggestions:
## Short Term Code
- No noise for eval test
- Out of sample - 20000 examples [implemented]
- Evaluate the oracle with plug in/true plugin
- 100 trials [implemented]

## Long Term Papers
- Find example where normal approaches wouldn’t work - existing methods not solvable
- Newsvendor with 2 inventory levels
- When is it better or worse - what benchmarks really measure that? = what are the best benchmark

## Long Term Experiment Changes
- Smaller shortest path 
   - 3x3
   - 1x1
- Different Data generation
   - Gaussian Data
   - Expoenntial Data from ICML experiment (asymmetric)

## Long Term Code Fixes
- Multiple initial starting points
- Solution Caching
- Refactor Code
- Allow for experiment running with a particular set of parameters
- Code to easily pull in and summarize experiment results

