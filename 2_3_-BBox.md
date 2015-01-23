Optimization Example-03-BBox

This example shows the process of setting up Optimo for single objective optimization. The objective of this example is to find the smallest bounding box for any arbitrary object. The parametric variables are the x, y, and z rotations of the object being bound. In the optimization process, the object will be rotated until the optimum rotation is reached- when the volume of the bounding box for that rotation of that object is as small as possible.

The conceptual mass family below is the object that will be optimized in this example. 

![BBox_RevitObject](http://i.imgur.com/fYyYZiJ.png)

To open and use this example, first open Revit 2015. Then, open the <i>Optimization Example-03-BBox.rfa</i> Revit family file, found in the <i>extras</i> folder in the Dynamo Packages folder (the way to get to that folder is shown in [Setup Tutorial](https://github.com/BPOpt/Optimo/wiki/1_1_-Setup-Optimo)). When you have the correct file open, click on the <i>Add-Ins</i> tab in Revit, and click on <i>Dynamo 0.7</i>. When Dynamo opens, navigate to that same <i>extras</i> folder and open the <i>Optimization Example-03-BBox.dyn</i> file in Dynamo. Then, in the <i>Select Model Element</i> node, click on <i>Change</i>, navigate to the Revit window, and click on the object in Revit.

<b>Video description will be added shortly</b>

The user can modify population number, lower and upper limits of optimization variables, and the number of objectives (in this example, only one objective is present).

![BBox_Full](http://i.imgur.com/3papLbg.png)

The “NSGA-II.InitialSolutionList” node creates a list of random numbers (the size of which is the population size) for each variable (initial population list) within the specified range. In this example we have 3 variables which are changing between -180 to 180 to create angle change to X, Y, and Z axis of the object in degree. The population list includes a placeholder for fitness function results which will be assigned when the fitness function results are evaluated. The fitness function in this example is the volume of the bounding box. 

The output of the “NSGA_II.InitialSolutionList” node is a list of lists of variables and objectives. Optimo is designed in a way that the user can modify the fitness functions without needing to change to the whole process or to write any script. A list of variables can be taken from the initial list of populations and can be used as an input to the defined fitness functions. Objective functions can be added and removed, but the “number of objectives” input must match the number of objective functions. In the latest version of Optimo the list of fitness values are calculated by applying fitness function to initial population list using "Function.Apply" node.

![BBox_Initial](http://i.imgur.com/GVTzwP6.png)
 
<!--In the Bounding Box fitness function custom node,-->
The purpose of the bounding box fitness function is simply to find the volume of the current bounding box. The fitness function takes in the object and the x, y, and z rotation values. Based on those values, the fitness function rotates the object and finds the volume of the resulting bounding box. This volume is the parameter that needs to be optimized (ideally, the bounding box would have a zero volume) 

![BBox_FF](http://i.imgur.com/nSWxhPQ.png)

The “NSGA-II.AssignFitnessFunction” node assigns the fitness function values to the population list.

The Dynamo graph below is contained inside the “NSGA_II Function” custom node. The function of this node is to run the NSGA II algorithm recursively to generate the specified number of generations. The first input to this custom node, “init” is a list containing two elements. The first element in the list is the counter that controls the number of iterations. The Fitness Function gets fed into the “NSGA_II Function” custom node as an input along with the lowerLimits and upperLimits. 

![](https://dl.dropboxusercontent.com/u/25537565/Github/Optimo/Point%20on%20Surface/NSGA%20Function.png)

The GenerationAlgorithm creates a new population based on the previous generation. This new generation is then evaluated with the same fitness functions, and the fitness function results overwrite the objectives’ values in this new generation. The “NSGA_II.Sorting” node takes the previous generation as well as the current generation, and ranks them in the equally optimal solution front based on their fitness (best results first). 

The “LoopWhile” node is essentially running in the “NSGA_II Function” node recursively. The number of loops depends on the iteration number inserted into LoopCompleteionCheck as an input. The init input gets incremented by one in each loop, and once init reaches the same value as completionCheck, the loop ends and the Dynamo program continues. The LoopBody input is the output from the NSGA_II function (it becomes the input for the recursive call to the NSGA_II Function node). The output gets written to a .csv file for viewing later, and is also drawn on screen in Dynamo to help visualize the solution.

![](https://dl.dropboxusercontent.com/u/25537565/Github/Optimo/Point%20on%20Surface/Loop.png)

The bottom part of the Dynamo graph simply takes the volume of both the original bounding box and the final optimized bounding box and displays them. 

![BBox_Results](http://i.imgur.com/bzrH71P.png)

The code below takes the original (unchanged) object's rotation and displays it in Dynamo. The Solid.Volume node shows the volume of the bounding box for the original object.

<!--Pic of top part(original)-->

The code below takes the final (optimized) x, y, and z rotation values, applies them to the original object, and displays the rotated object in Dynamo. The Solid.Volume node shows the volume of the bounding box for the final rotated (optimized) object.

<!--Pic of bottom part(optimized)-->

The result of running the Bounding Box example 50 times is shown below.

<!--Pic of result-->