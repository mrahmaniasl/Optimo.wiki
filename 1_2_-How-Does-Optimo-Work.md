Optimo is an integrated system that is developed for enabling designers to optimize building performance problems with multiple objectives in [Dynamo](http://dynamobim.org/). Optimo uses an evolutionary Multi-objective Optmization (MOO) algorithm ([Non-dominated Sorting Genetic Algorithm-II or NSGA-II](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=996017&tag=1)) to create a package of nodes in Dynamo that can help designers optimize multiple conflicting objectives and approach to a set of optimal solutions. 

Optimo includes four nodes:

1. **Initial Solution List**: Generates the initial set of random variables within the provided range and with the size of population defined by user. The output of this node is a list of variables and objective. The objective values are null and they are assigned by **Assign Fitness Function Results** node.

2. **Assign Fitness Function Results**: Gets a list of objective values as input parameters and assigns them to the population list. This workflow enables the Optimo to accept objective functions as nodes or packages of nodes. 

3. **Generation Algorithm**: Gets the parents solution list in each generation (initial solution list at the beginning of optimization process) and generates the children solution list using genetic algorithm. The objectives are assigned using **Assign Fitness Function Results** again.

4. **Sorting**: Uses Pareto Front sorting to sort the solutions.

------------------------------------------------------------------------------------------------------------------

<b>For future versions of optimo:</b>

<i>Future versions of Optimo will have support for two more optimization algorithms- SMPSO and MOEAD</i>

<ol> 
<li>NSGA II<br>
<ul><li>NSGA is a non-domination based genetic algorithm for multi-objective optimization. It works in the following way: An initial population is initialized and sorted. Each individual in the population is sorted based on their fitness (determined by the fitness functions). The parents for the next generation of population are selected by using binary tournament selection. These parents create the next generation with crossover and mutation operators. This continues until a goal is reached or until a set number of generations has been created.</li>
<li>NSGA II is best used for problems with a PF that consists of several non-continuous convex parts.</li>
</ul></li>
<li>PSO and SMPSO<br>
<ul><li>A PSO (Particle Swarm Optimization) algorithm works similarly to how a flock of birds moves towards a source of food: each bird follows a leader (one who is currently closest to the goal) with a certain velocity based on their distance from the leader. The farther away the bird is from the leader, the faster it will go. If any other bird is closer to the goal, then they become the leader. In the algorithm, the birds are part of the population (particles in this case), and the food source is the target goal (determined by the fitness functions). Even though this is not a genetic algorithm, mutation operators are still used to get the population out of a local optimum (if needed).</li>
<li>SMPSO is the most diverse algorithm, as it excels in all test cases except for ZDT3 (see below). </li>
</ul></li>
<li>MOEAD<br>
<ul><li>MOEAD is an evolutionary multi-objective optimization algorithm based on decomposition. It works in almost the same way as NSGA II. The only difference is that instead of viewing all objectives as one problem, this algorithm splits up objectives and optimizes them individually. Then, all of these solutions are compared together. The best (based on the fitness functions) solutions will be chosen as a jumping off point for the next generation.</li>
<li>MOEAD did not do better than the other algorithms in any of the tests below, however it was very close to the leader in some cases. It also outperformed the other two algorithms in some UF test cases.</li>
</ul></li>
</ol>

------------------------------------------------------------------------------------------------------------------

<b>Performance of NSGA II/SMPSO/MOEAD Tested Using ZDT and DTLZ Problem Families</b>

![zdt/dtlzResults](http://i.imgur.com/Kr3bJPN.png)

All three algorithms were compared using the above chart of test results (number of iterations taken to reach PF; lower number is better) for the ZDT(Zitzler-Deb-Thiele) and DTLZ(Deb-Thiele-Laumanns-Zitzler) problem families. They are described below. 

<u>ZDT1</u>- Tests for a convex Pareto-optimal front(PF)

<u>ZDT2</u>- Tests for opposite of ZDT1 (concave PF)

<u>ZDT3</u>- Tests for discrete PF- PF consists of several noncontinuous convex parts

<u>ZDT4</u>-Tests for the algorithm's ability to deal with multimodality (tests 21^9 PFs)

<u>ZDT6</u>- Tests algorithm with a non-uniformly distributed PF where the density of solutions is lowest near the PF and biggest away from the PF

<u>DTLZ1</u>- Tests for a linear PF

<u>DTLZ2</u>- Tests for a PF with the shape of a quadrant of a sphere

<u>DTLZ3</u>- Tests for the algorithm's ability to converge on a given PF

<u>DTLZ4</u>- Tests for a good distribution of solutions

<u>DTLZ5</u>- Tests for a curved PF

<u>DTLZ6</u>- A more difficult version of DTLZ5

<u>DTLZ7</u>- Similar to ZDT3, this tests an algorithm's ability to maintain sub-populations in different PF regions

These results may be used as a guide when deciding which algorithm to use in Optimo- based on your problem's expected Pareto front, one algorithm might be better than the other two.

------------------------------------------------------------------------------------------------------------------

<b>Performance of NSGA II/SMPSO/MOEAD Tested Using UF Problem Family</b>

![ufResults](http://i.imgur.com/Ec10eK4.png)

The above results are for the UF (unconstrained) set of test problems. The results show how close the algorithm got to the desired PF (lower number is better). The expected Pareto fronts and Pareto sets for each problem are shown below. 

UF1- 

![uf1](http://i.imgur.com/sFb2dYx.png)

UF2- 

![uf2](http://i.imgur.com/hfxGAM6.png)

UF3- 

![uf3](http://i.imgur.com/kMjHlsl.png)

UF4- 

![uf4](http://i.imgur.com/CK8opHc.png)

UF5- 

![uf5](http://i.imgur.com/tKn9g3V.png)

UF6- 

![uf6](http://i.imgur.com/u8D0gc6.png)

UF7-

![uf7](http://i.imgur.com/5PMPPth.png)

UF8- 

![uf8](http://i.imgur.com/TZPKssi.png)

UF9- 

![uf9](http://i.imgur.com/enA1cgi.png)

UF10- 

![uf10](http://i.imgur.com/8onBJlY.png)

These results may be used as a guide when deciding which algorithm to use in Optimo- based on your problem's expected Pareto front, one algorithm might be better than the other two.