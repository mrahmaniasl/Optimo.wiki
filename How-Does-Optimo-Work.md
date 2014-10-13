Optimo is an integrated system that is developed for enabling designers to optimize problems with multiple objectives in [Dynamo](http://dynamobim.org/). Optimo uses an evolutionary Multi-objective Optmization (MOO) algorithm ([Non-dominated Sorting Genetic Algorithm-II or NSGA-II](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=996017&tag=1)) to create a package of nodes in Dynamo that can help designers optimize multiple conflicting objectives and approach to a set of optimal solutions. 

Optimo includes four nodes:

1. **Initial Solution List**: Generates the initial set of random variables within the provided range and with the size of population defined by user. The output of this node is a list of variables and objective. The objective values are null and they are assigned by **Assign Fitness Function Results** node.

2. **Assign Fitness Function Results**: Gets a list of objective values as input parameters and assigns them to the population list. This workflow enables the Optimo to accept objective functions as nodes or packages of nodes. 

3. **Generation Algorithm**: Gets the parents solution list in each generation (initial solution list at the beginning of optimization process) and generates the children solution list using genetic algorithm. The objectives are assigned using **Assign Fitness Function Results** again.

4. **Sorting**: Uses Pareto Front sorting to sort the solutions.