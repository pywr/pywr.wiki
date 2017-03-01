This page documents some common exceptions raised by the model, with suggestions for solutions.

## JSON parse errors
All of the exceptions in this section can occur when parsing a JSON model file. Usually the line number will give you a good idea as to the location of the problem.

### JSON: trailing comma
```
ValueError: Expecting property name enclosed in double quotes: line 26 column 13 (char 656)
```

This happens when a list or dictionary ends with a trailing comma, e.g. `[1, 2, 3,]`

### JSON: missing comma
```
ValueError: Expecting ',' delimiter: line 28 column 9 (char 675)
```

This happens when a list or dictionary is missing a comma, e.g. `"nodes": { ... }, { ... } {...}`

### JSON: unbalanced quotes
```
ValueError: Invalid control character at: line 12 column 42 (char 234)
```

This happens if you forget to close the quotes on a string, e.g. `"Central reservoir`

### JSON: missing quotation marks
```
ValueError: Expecting property name enclosed in double quotes: line 15 column 13 (char 306)
```

This happens when you forget to use quotation marks for a string, e.g. `{name: Central reservoir}`

## Model structure errors

### Not part of a valid route
```
ModelStructureError: Node is not part of a valid route: A to B
```

All routes in Pywr must begin with an Input and end with an Output (or one of their subclasses, e.g. Catchment). This error is raised when this is not the case (e.g. a dead-end with a Link node)

## Model load errors

### Failed to identify frequency of dataset
```
IndexError: Failed to identify frequency of dataset "???"
```

This happens when the input data to a DataFrameParameter has non-sequential dates. e.g. missing dates, or duplicate dates.

## Model run errors

### Solution is unbounded
```
RuntimeError: solution is unbounded
```
This occurs when the solution involves an infinite flow between two nodes. This can happen if an input node with no max flow (the default) is connected to an output node with no max flow (the default). The fix is to limit either the input or output.

### No feasible solution
```
RuntimeError: no feasible solution exists
```

Often this is causes by issues related to minimum flows. This can occur if a `Catchment` node has a negative flow in it's input timeseries. Alternatively it can happen when a node has a minimum flow which can not be met - e.g. a `Catchment` without an unbound `Output` at the end of the river, or a pipe which cannot draw enough water.