<b>How it works:</b>

<ol> 
<li>NSGA II<br>
<ul><li>Description will be added shortly</li>
<li>Uses for NSGA II will be added shortly</li>
</ul></li>
<li>PSO and SMPSO<br>
<ul><li>Description will be added shortly</li>
<li>Uses for NSGA II will be added shortly</li>
</ul></li>
<li>MOEAD<br>
<ul><li>Description will be added shortly</li>
<li>Uses for NSGA II will be added shortly</li>
</ul></li>
</ol>

<b>To Set Up Optimo Version 0.0.7:</b>

<u>Setting up the Dynamo code below:</u>

Note: This version of Optimo has been improved to allow the user to set their own fitness functions much more easily. Instead of having to change the fitness function in two different places in Dynamo, now the user can set their fitness function only once as a custom node. Also, the function loop has been changed slightly, although the functionality remains the same. Future versions of Optimo will include the SMPSO and MOEAD algorithms.

Overall 
![Overall Diagram](http://i.imgur.com/KeNhUAS.png)

<!-- Talk about overall code here -->

![Fitness Function](http://i.imgur.com/bnjKuly.png)

<!-- Talk about fitness functions here -->

![NSGA II Loop](http://i.imgur.com/mVG5N32.png)

<!-- Talk about main loop code here -->

![Loop Completion Check](http://i.imgur.com/8F9xunn.png)

<!-- Talk about loop completion check code here -->

<b>For Older Versions of Optimo:</b>

<u>Setting up the Dynamo code below:</u> 

The NSGA_II.InitialSolutionList node creates a list of numbers(initial population) within the range specified and with the number of deifined variables . The number of variables can be changed by adding or removing an index to the List.Create node (both for upper and lower limits, they must have the same number of indexes). 
The population size is simply the number of elements defined in the population node. The objectives are the functions that are going to be optimized. 
The output of the NSGA_II.InitialSolutionList node is a list of lists (lists of variables and objectives). The objectives are all zero when they come out of InitialSolutionList and will be overwritten when the fitness functions are specified. 
Any population can be taken from the initial list of populations and can be used as an input to the fitness functions. For instance, in the image below, the first and only variable list is being used to drive two fitness functions: x^2 and (x-2)^2. These functions form the SCH optimization problem, which is being used as an example.
You can replace the SCH functions (Schaffer function N.1 http://en.wikipedia.org/wiki/Test_functions_for_optimization) in the main graph and NSGA-II function to create your own optimization problem. 
Objective functions can be added and removed, but the numObjectives input has to match the number of objective functions. 
After the objective functions are calculated, they overwrite the zeroes that were created in the initial population node. This happens in the NSGA_II-AssignFitnessFuncResults.

**The description will be completed soon and video tutorial will be added.**

![Muli-objective Optimization-SCH Problem](https://dl.dropboxusercontent.com/u/25537565/Github/NSGA-II-SCH%20Problem.PNG)

The Dynamo code below is contained inside of the NSGA_II Function custom node. The function of this node is to run the NSGA II algorithm recursively to generate the specified number of generations. The first input to this custom node, "init" is a list containing two elements. 
The first element in the list is (a counter)... 
The second element in the list is the population from the previous generation. This gets fed into the NSGA_II.GenerationAlgorithm as an input along with the lowerLimits and upperLimits (which serve the same purpose as in the main Dynamo file). The Generation Algorithm creates a new population based on the previous generation. 
This new generation is then tested with the same fitness functions as the main Dynamo file (x^2 and (x-2)^2), and the fitness function results override the objectives in this new generation. 
The NSGA_II.Sorting node takes the previous generation as well as the current generation, and re-arranges them in order based on their fitness (best results first).
The result gets added to a list which contains all of the previous generations' data. The data from all of the generations will be exported to a file when the algorithm finishes running.

![NSGA-II-SCH Function](https://dl.dropboxusercontent.com/u/25537565/Github/NSGA-II-Function.PNG)

The Dynamo code below is contained inside of the NSGA_II Loop custom node. This node is essentially running the code in the NSGA_II Function node recursively. The amount of times the code runs is dependent on the completionCheck input. The init input gets incremented by one each time the code runs, and once init reaches the same value as completionCheck, the loop ends and the Dynamo code continues. The mutator input is the result from the NSGA_II function (it becomes the input for the recursive call to the NSGA_II Function node).

![NSGA-II-Loop](https://dl.dropboxusercontent.com/u/25537565/Github/NSGA-II-Loop.PNG)