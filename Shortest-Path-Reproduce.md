Loss Function Hyperparameters
- finite_diff_sch: [C, B]
- h_exp: [-0.2, -0.25, -0.33, -0.5, -1]  
- h_schedule: [True, False] 


Model Hyperparameters
- epochs: [30, 50]
- lr
- lr_scheduler: [True, False]
- momentum? (Not implemented)
- early_stopping? (Not implemented)

Other
- multiple random initializations (Not implemented)
- weight initialization from MSE model (Not implemented)
- weighted combination of SPO and DSL (Not implemented)

Problems:
- Why is val regret the same as test regret?

Suggestions:
