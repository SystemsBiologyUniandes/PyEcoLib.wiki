# Cells Sizes Matrix
The simulations in PyEcoLib generate a .csv files after each simulation, which are used in the examples to graph the results.
The structure of the output is as follows:


| time      | Cell1          | Cell2  |Cell3  |
|----------|----------|----------|----------|
|0|	3|	3|	3|
|1.8	|3.2153	|3.2153	|3.2153|
|3.6	|3.446	|3.446	|3.446|
|5.4	|3.6934	|3.6934	|3.6934|

This is a representation of an output file, as you can see the structure is matrix which each column represent a cell except for the first that is the time that the simulator taken, each row represent the size of the cell in the time that indicate the first column.

# dataFSP
This file show you the mean size and size variation with respect to the time and the structure is as follows:

| time | Meansize | Varsize |
|------|----------|---------|
| 0.2  |2.9999999999999996 | 1.9804493165862944e-31 |
| 0.18 |3.0208666501701553 | 4.056957273282736e-20  |
| 0.36 | 3.0418784393700857 | 3.333727784690045e-17 |
| 0.54 | 3.063036377121577 | 1.8320063677952914e-15 |
| 0.72 | 3.0843414799681774 | 3.2388791082201065e-14 |

# dataDSM

| time | s_b | s_d |
|------|-----|-----|
| 3.0  | 3.0 | 16.2 |
| 3.0  | 3.0 | 16.2 |
| 3.0  | 3.0 | 16.2 |
| 1.5  | 4.3923 | 16.2 |
