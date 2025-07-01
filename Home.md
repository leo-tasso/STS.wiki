Notes: 
* tested dual viewpoints
* bounds and domains propagations. 39s vs 2.1 m
* different search strategy first home then away (maybe not mention)
* try swapping weeks and periods in search strategy annotations
* tested CP version with matches ids with domain in 1..num_slots as variables
    * better for n=12, no improvement for n=14
    * better without symmetry breaking constraints, no change with implied constraints
* symmetry breaking constraints for weeks and periods in SAT, SMT and MIP are less strict versions of the CP constraint
    * instead of ordering all weeks/periods, order only the first pair of weeks/periods
