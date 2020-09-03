The simulations in PyEcoLib generate a .csv files after each simulation, which are used in the examples to graph the results.
The structure of the output is as follows:


| time      | Cell1          | Cell2  |Cell3  |
|----------|----------|----------|----------|
|0|	3|	3|	3|
|1.8	|3.2153	|3.2153	|3.2153|
|3.6	|3.446	|3.446	|3.446|
|5.4	|3.6934	|3.6934	|3.6934|

This is a representation of an output file, as you can see the structure is matrix which each column represent a cell except for the first that is the time that the simulator taken, each row represent the size of the cell in the time that indicate the first column

