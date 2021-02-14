# Pruning enhancements

### Null move pruning

Idea: There is always some move that improves your position. Making a null move can be considered a lower bound on the score. 

### Reductions

Similar to pruning, these are depth reductions based on certain criteria.

# Move ordering enhancements

Move ordering from best->worst is ideal.

### Killer Heuristic

Idea: A good move in the past (i.e. Qf7) is favored.

# Algorithm modifications

PV Search (null window)