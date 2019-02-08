The ALOGIT-Python module could take the following structure,

- ALOGIT-Python module
  - Solvers module, contains callable classes (or factories) for distinct
    problems (logit, mixed-logit, _etc._)
  - Model class, containing the definition of the model (type of model, utility
    function) and the values of observed variables for each alternative
  - Estimation routine, estimates model parameters given a model and solver.
    Returns a 'solution' named tuple that holds all data related to the solution
    and estimation procedure (errors _etc._)


An example estimation using the Python module could take the following form,

```python
import pyalogit

# Construct the utility function and read labels from the input file
model = pyalogit.Model(from_yaml='./transport_problem.yml')
# Use the real data to build a table of records, i.e. actually calculate the
# variables for each record (and read the actual choices?)
model.load_data('./transport_survey.csv')

# Construct the solver
solver = pyalogit.solvers.LinearLogit(minimiser='Newton-Raphson', seed=58304)

# Estimate the logit model paramters
solution = pyalogit.estimate(model, solver, iterations=5)

# Print the estimated parameters
print(solution.parameters)
```
