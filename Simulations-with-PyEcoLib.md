# How to do simulations with PyEcoLib?
PyEcoLib have a principal object call Simulator, in that object you can find all the functionalities to do a simulation.
To call the libraries from your scripts is like this:

`from PyEcoLib.simulator import Simulator`

The next step is call the object Simulator, Simulator is the main object in the library. This object has most of the function that can be used to study cell size dynamics.:

`Simulation = Simulator(ncells, gr, sb, steps, CV2div = 0, CV2gr = 0, lamb=1, V0array=None)`

The params that receive are:

### Required params:
> * ncells: Number of cells to simulate
> * gr: Growth Rate (log(2)/doubling time)
> * sb: Mean newborn cell Size
> * steps: Division Steps that trigger the cell splitting
### Optional params:
> * V0array: Array with the initial sizes of the cells (By default, all cells start at size sb). This array has to have the same dimension than the number of cells
> * CV2div: Squared coefficient of variation of septal position. By default, this parameter is zero (A typical value is 0.001)
> * CV2gr: CV2gr. Squared coefficient of variation of cell-to-cell growth rate (zero by default). (A typical value is 0.02)
> * lamb: Parameter of division strategy. ![equation](https://latex.codecogs.com/gif.latex?%5Clambda%3C0%0D%0A). ![equation](https://latex.codecogs.com/gif.latex?%5Clambda%3D1%0D%0A%0D%0A)defines the adder (by default).  ![equation](https://latex.codecogs.com/gif.latex?0%3C%5Clambda%3C1%0D%0A) is timer-like and .  ![equation](https://latex.codecogs.com/gif.latex?1%3C%5Clambda%3C%5Cinfty%0D%0A) is sizer-like. In optimal growth conditions lamb=1 and in slow growing E. coli cells, lamb is close to 1.5. Some other rod-shaped cells show different lamb between 0.5 and 2

# Simulator functionalities

### Implemented functions:





* ### Obtaining the size dynamics for all the cells in the simulation.

```
Simulation.szdyn(tmax, sample_time, nameCRM = "./dataCRM.csv")
```
Defining a maximum time tmax and a sampling time sample_time with units of inverse growth rate, the function returns a file with default name "./dataCRM.csv". 

The first row is the time from 0 to tmax, sampled periodically with period sample_time. Subsequent columns correspond to the size of each cell at those times.

| time      | Cell1          | Cell2  |Cell3  |
|----------|----------|----------|----------|
|0|	3|	3|	3|
|1.8	|3.2153	|3.2153	|3.2153|
|3.6	|3.446	|3.446	|3.446|
|5.4	|3.6934	|3.6934	|3.6934|




* ### Estimating numerically the trends of cell size dynamics

```
Simulation.szdynFSP(tmax, CV2sz = 0, nameFSP = "./dataFSP.csv")
```
Estimate numerically the dynamics of the mean and variance of the size distribution with default name "./dataFSP.csv". The variability in the starting cell size can be set by the parameter CV2sz corresponding to the square coefficient of variation of the size.


|time	|Meansize|	VarSize|
|-----|-----|-----|
|0.9	|3.105794772|	1.60E-11|
|1.08	|3.127397282|	9.57E-11|
|1.26	|3.149150051|	4.34E-10|
|1.44	|3.171054121|	1.61E-09|

* ### Simulating the division strategy 

```
Simulation.divstrat(tmax, sample_time, nameDSM = "./dataDSM.csv")
```
This function runs a simulation similar to szdyn producing a file with default name "./dataDSM.csv" the first row is the size at birth, the second row is the size at division and the third column corresponds to the time when division occurs


|S_b	|S_d	|time|
|-----|-----|-----|
|2.8486	|6.0399	|37.8|
|1.5	|7.0832	|37.8|
|3.5025|6.2172	|37.8|

* ### Estimating numerically the division strategy
```
Added,cv2=Simulation.SdStat(sb)
```
Returns an array consisting on the mean added size at division ("Added") and the squared coefficient of variation of this added size ("cv2"). 


The following functions can be useful when you are simulating gene expression:

* ### Initialize cells
```
Simulation.initialize_cells(V0array)
```
This function initialize cells. However, you have to define the object "Simulation" before. If V0array is not given, all cells start with size sb (Defined with Simulator). The length of V0array must be equal to the number of cells in the simulator.

* ### Simulate cells
```
Simulation.simulate(tmax)
```
After initialize cells, simulation is performed during a time interval with duration tmax>0.

* ### Obtain the time to the next division step
```
Simulation.get_next_t(n)
```
Returns the time to the next division step for the cell with index n.

* ### Obtain the growth rate of any cell
```
Simulation.get_gr(n)
```
Returns the growth rate of the cell with index n.

* ### Estimate how any cell will get split
```
Simulation.get_dp(n)
```
Returns the division parameter (the inverse between the size at division and the size of the new cell) for the cell with index n (0.5 by default).

Advanced functions: