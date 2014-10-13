 * Getting Started
   * [Setup Optimo](https://github.com/mrahmaniasl/Optimo/wiki/Setup-Optimo)
   * How Does Optimo Work

 * Optimo Samples

 * Create Your Own Optimo Solution

Build the Optimo project (not the Optimo solution) in Visual Studio and import the Optimo Library to Dynamo 0.7.2. If you do not have access to visual Studio, you can download the dll file [here](https://dl.dropboxusercontent.com/u/25537565/Github/Optimo.dll).

Setting up the Dynamo code below: 
The NSGA_II.InitialSolutionList node creates a list of numbers(initial population) within the range specified and with the number of deifined variables . The number of variables can be changed by adding or removing an index to the List.Create node (both for upper and lower limits, they must have the same number of indexes). 
The population size is simply the number of elements defined in the population node. The objectives are the functions that are going to be optimized. 
The output of the NSGA_II.InitialSolutionList node is a list of lists (lists of variables and objectives). The objectives are all zero when they come out of InitialSolutionList and will be overwritten when the fitness functions are specified. 
Any population can be taken from the initial list of populations and can be used as an input to the fitness functions. For instance, in the image below, the first and only variable list is being used to drive two fitness functions: x^2 and (x-2)^2. These functions form the SCH optimization problem, which is being used as an example.
You can replace the SCH functions (Schaffer function N.1 http://en.wikipedia.org/wiki/Test_functions_for_optimization) in the main graph and NSGA-II function to create your own optimization problem. 
Objective functions can be added and removed, but the numObjectives input has to match the number of objective functions. 
After the objective functions are calculated, they overwrite the zeroes that were created in the initial population node. This happens in the NSGA_II-AssignFitnessFuncResults.

**The description will be completed soon and video tutorial will be added.**

![Muli-objective Optimization-SCH Problem](https://dl.dropboxusercontent.com/u/25537565/Github/NSGA-II-SCH%20Problem.PNG)

![NSGA-II-SCH Function](https://dl.dropboxusercontent.com/u/25537565/Github/NSGA-II-Function.PNG)

![NSGA-II-Loop](https://dl.dropboxusercontent.com/u/25537565/Github/NSGA-II-Loop.PNG)