The YAML problem file could take a structure like the following,

```yaml
title: Transport Problem
choices: # The choices available
  - bus
  - tram
  - car
  - cycle
data: # Labels of the raw input data, for example list of fields in a csv file
  - income
  - cost_by_bus
  - cost_by_tram
  - cost_by_car
  - cost_by_cycle
  - time_by_bus
  - time_by_tram
  - time_by_car
  - time_by_cycle
  - transfers_bus
  - transfers_tram
data_file: './transport_survey.csv' # Location of the data file
variables: # The observed variables in the logit model
  - cost/income
  - time
  - transfers
values: # The definition of the observed variables, for each alternative,
        # in terms of the raw data
  - bus:
    - cost/income: cost_by_bus/income
    - time: time_by_bus
    - number_of_transfers: transfers_bus
  - tram:
    - cost/income: cost_by_tram/income
    - time: time_by_tram
    - number_of_transfers: transfers_tram
  - car:
    - cost/income: cost_by_car/income
    - time: time_by_car
    - number_of_transfers: 0
  - cycle:
    - cost/income: cost_by_cycle/income
    - time: time_by_cycle
    - number_of_transfers: 0
```

The utility function for each choice in this simple linear example is then the
dot product of the parameters vector (often called beta) and the values of the
observed variables for each alternative (plus the unobserved part). For more complicated models the utility can be defined manually.