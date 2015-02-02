[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/oc7znmsJ_vw/0.jpg)](http://www.youtube.com/watch?v=oc7znmsJ_vw)

**Optimization Example-02-SCH Video**
<a href="http://www.youtube.com/watch?v=oc7znmsJ_vw" target="_blank"><img src="https://dl.dropboxusercontent.com/u/25537565/Github/Optimo/BBox/YouTube.png"/></a>

This example shows the setup for a simple multi-objective optimization algorithm. This example uses the SCH test function optimization problem—[Schaffer function N.1 Test_functions_for_optimization](http://en.wikipedia.org/wiki/Test_functions_for_optimization). For a more complex example using Optimo see [BIM-based Parametric Building Energy Performance Multi- Objective Optimization](https://dl.dropboxusercontent.com/u/25537565/Papers/eCAADe/BIM-based%20Parametric%20Building.pdf). 

The test functions are useful to evaluate the optimization algorithm. The SCH test function tries to minimize two conflicting objectives as demonstrated in the image below. When trying to minimize one of the fitness functions, the other function value increases. You can replace the SCH fitness functions to create your own optimization problem. 

![](https://dl.dropboxusercontent.com/u/25537565/Github/Optimo/SCH/Presentation1.png)

The Dynamo graph for the SCH test function is provided in the image below. As you can see the number of objectives is changed to two to match with the SCH problem definition. The results of fitness function 1 and 2 are put into a list of fitness functions using “List.Create” node. 

![](https://dl.dropboxusercontent.com/u/25537565/Github/Optimo/SCH/Dynamo%20Graph.png)

The “NSGA-II Function” custom package is similar for all Optimo examples. You can see the graph of this custom package below. 

![](https://dl.dropboxusercontent.com/u/25537565/Github/Optimo/Point%20on%20Surface/NSGA%20Function.png)

As mentioned before, there are multiple optimal solutions (Pareto Optimal solutions) for contrasting objective functions. The image below shows a set of best solutions for the SCH test.

![](https://dl.dropboxusercontent.com/u/25537565/Github/Optimo/SCH/Pareto%20Front%20SCH.png)