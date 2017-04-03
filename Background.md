# **FIRST 2017 Motion Planning** for go to goal driver assist

## Findings
This research project explored means of pre-calculating the motion planning task related to placing a peg once in sight of the reflector strips, storing the trajectories in a lookup table to be queried at run time.  Simulations showed that this motion planning task can be achieved in almost every case by a combination of circular arcs, quickturns, and straightline reverse maneuvers.  These maneuvers could probably be calculated in real-time, a la A Path Following a Circular Arc. 

This was initially intended as a means of using a planner to discover optimized paths based on third-degree polynomials, but due to competing project priorities and the finding that quadratic curves were adequate ended up instead utilizing only circular arcs, quickturns, and straightline paths.  

One could likely quickly calculate the circular path to a desired location and bearing in real-time (cf. A Path Following a Circular Arc).  A real-time calculation might confer some advantages over a table lookup. One possible advantage of using the precalculated planning approach explored here is that it provides the ability to comprehensively validate trajectories and optimize their path lengths in advance. The planning approach described in this document should be useful for validating a real-time approach in simulations.  It could also still be used as a fallback in case resources fail to materialize for coding a real-time approach.

The remainder of this document will address the offline planning approach using a combination of backwards and forwards planning stages in a discretized setting.

# Background and Operation
The go-to-goal objective is to be able to provide driver assist when within striking distance of the peg and either assist the driver or take over completely in guiding the robot to a configuration near the peg such that the robot can easily place the gear on the peg. 

Given a map, initial location and heading, goal location, and cost function, the task is to provide the low cost path to goal for all valid initial locations.  Each trajectory can be converted into motion control signals. 

The table is queried by providing the current location and heading (x, y, h).  The query returns a trajectory comprising a sequence of from one to four maneuvers that lead to a goal state. An example of a four-step trajectory might be: (1) back up 11.3 inches along the current heading, (2) quickturn 54 degrees, (3) move forwards for 24 inches along a right hand (clockwise) circular arc at a turning radius of 15 inches, (4) move forwards for 42 inches along a left hand (counterclockwise) circular arc of turning radius for 55 inches. The table can be re-queried along the way for improved accuracy.

The task of converting said trajectory into drivetrain control signals is not addressed here, would be a separate and subsequent step, and is out of the scope of this document.

# Development
Paths are discovered using a optimizing four-stage planner comprised of two backwards planning stages followed by two forwards planning stages. The geometric representations of the trajectories include gentle arcs (e.g. Sun et al., 2014), tight turns, (cf. McNaughton et al., 2011 and Gu et al., 2013), quick turns, and straight line forward and reverse maneuvers. The plan table uses a 4D-configuration space including 2D position, heading and steering angle (cf.  Rufli and Siegwart (2010).  

This can be viewed as a simplified form of a state lattice based planner using a globally fixed state lattice, static state-space and time, and single resolution lattice (cf. Wang et al., 2011, Hardy and Campbell, 2013 and Kala and Warwick, 2013). 

# Implementation Steps
1. Discretized the configuration space into one inch squares and 180 or 360 degree headings.
1. First stage backwards planner connects goal states with all other states that can be achieved in a single constant curvature path.
1. Second stage backwards planner uses space-filling arcs to create tributaries of shorter paths that feed into the paths discovered in stage 1.
1. Mask obstacles and unreachable states.
   * 45% states were found to be unreachable
   * This reduced the time required to run stage 1 planner by 60% 
   * This also reduced table size by 45%
1. Implemented the second state planner 
   * Second stage is able to find paths for 60% of the reachable states. 
1. Implemented third stage forward planner using quickturn
   * This stage is able to find paths for 80% of the remaining 40% of unsolved states.
   * This brings the total coverage to 94%
1. Run path validity checker over all paths in table
   * Avg error is within a few inches over all paths, and less than an inch for paths less than 5’ from goal.
1. Ensure that every path leads to a goal stage
1. Implemented fourth stage forwards planner to handle remaining tight spots
   * This stage handles cases where the robot is nose against an obstacle.  It backs up or drives forwards in a straight line until it encounters a previously filled state. 
   * This brings total coverage to 99.6%
1. Configure planner to robot and playing field specifications
   * Set collision map and goal state to cad specs
   * Moved robot origin from nose to robot center (TBD)
1. Create iPython notebooks for simulating planner stages and visualizing results.
   * Collision map
   * Field drawings
   * Example trajectories
   * Evaluation and simulated test results
1. Reran planner for the side peg 


## Figure 0. Top view of one half of an airship. 
The red line corresponds to the lift and peg nearest the Alliance Station.  The blue lines correspond to the pegs on the other two lifts. The black diagonal lines between the pegs are the dividers.
![Figure 0. Top view of one half of an airship.](https://github.com/pluteski/first2017mp/blob/master/images/top_view_airship.png)

## Figure 1. Circular arc paths discovered by the first stage planner.  
Blue rectangle is outline of the robot.  Red line is the goal peg. Diagonal line is the divider. Upper border is the Alliance Station. 
![Figure 1. Circular arc paths discovered by the first stage planner.](https://github.com/pluteski/first2017mp/blob/master/images/nested_arcs.png)

## Figure 2. Sample of paths discovered by stage 1 planner
This illustrates a set of paths discovered by the stage 1 backwards planner, all following a single arc.
![Figure 2. Sample of paths discovered by stage 1 planner, all following a single arc.](https://github.com/pluteski/first2017mp/blob/master/images/example_stage1_arc.png)

## Figure 3: fleur-de-lis pattern used in stage 2 planner. 
A robot near a first stage plan (depicted by the gold arrow) but pointing up, east, or south can smoothly join the direct path to goal found in stage 1 by using a right hand turn (the red path).  Ones lying below the first stage path and pointing down, east, or north can join it using a left turn (the blue path).
![Figure 3: fleur-de-lis pattern used in stage 2 planner.](https://github.com/pluteski/first2017mp/blob/master/images/stage2_fleur_de_lis.png)

## Figure 4a: Unreachable state due to collision with field wall.
![Figure 4a: example of an unreachable state due to collision with field wall.](https://github.com/pluteski/first2017mp/blob/master/images/collision_wall.png)

## Figure 4b.  Unreachable state due to collision with divider.
![Figure 4b.  Example of unreachable state due to collision with divider.](https://github.com/pluteski/first2017mp/blob/master/images/collision_divider.png)

## Figure 4.  Sample of stage1 states taken from a planning run. 
Each of these states gives a path along the shortest distance circular arc leading directly towards the goal.
![Figure 4.  Sample of stage1 states](https://github.com/pluteski/first2017mp/blob/master/images/stage1_state_flow.png)

## Figure 5.  Small sample of stage 2 paths from a training run. 
Stage 2 paths use a tight turn to join a stage 1 path (stage 1 path not show here). The turn radius is selected to be 15”, which is the smallest radius turn where the wheels on one side are in the same location before and after the maneuver. 
[https://github.com/pluteski/first2017mp/blob/master/images/stage2_flow.png](Figure 5.  Small sample of stage 2 paths from a training run.)

## Figure 6. Another sample of stage2 paths from a planning run.
All of these paths use a tight right hand turn (15” radius) taking the robot to a point where there is already a left hand turn available from stage1 that takes robot directly to a goal orientation.
![Figure 6. Another small sample of stage2 paths](https://github.com/pluteski/first2017mp/blob/master/images/stage2_flow2.png)

## Figure 7. Sample of states take from a planning run. 
Two fleur-de-lis tributaries discovered by stage2 planner lead into a stage1 path that connects directly to a primary goal. Each of the tributaries follows a 15” right and left turn respectively, leading into the stage1 path, thereafter following a left hand turn having radius 51.0” the remainder of the way to goal.
![Figure 7. Two fleur-de-lis tributaries discovered by stage2 planner lead into a stage1 path](https://github.com/pluteski/first2017mp/blob/master/images/stage2_paths.png)

## Figure 8. Examples of stage 1 paths found by the planner. 
![Figure 8. Examples of stage 1 paths found by the planner. ](https://github.com/pluteski/first2017mp/blob/master/images/stage1_paths.png)

## Figure 9. Examples of 2 stage paths found by the planner. 
Some of the stage2 paths are 15” turns and the others are quick turns. A quick turn can be spotted by looking for an arrow that stays in the same location but swivels to a new heading.
![Figure 9. Examples of paths found by the planner having two stages. ](https://github.com/pluteski/first2017mp/blob/master/images/stage2_paths_2.png)

## Figure 10. Examples of 3 stage paths found by the planner.
![Figure 10. Examples of paths found by the planner having three stages.](https://github.com/pluteski/first2017mp/blob/master/images/stage3_paths.png)

## Figure 11. Examples of 4 stage paths found by the planner. 
Note use of reverse to back away from the wall. Also note the path near goal that backs away from the goal to find a better path to goal.
![Figure 11. Examples of four stage paths found by the planner.](https://github.com/pluteski/first2017mp/blob/master/images/stage3_paths.png)


# Compute time and memory
1. Stage 1 takes about 7 hours.
1. Stage 2 takes about 1 hour.
1. Stage 3 takes about 45 minutes
1. Stage 4 takes about 20 minutes

The application can be comfortably run on a machine having eight gigabytes of memory. 

# Summary of results
The planner is able to cover 99.6% of the state space using combinations of circular arcs, quickturns, and straightline maneuvers, including reverse direction.  

# Lookup Table Size
The size of the configuration space is the number of grids in the discretized x,y plane times the number of angles in the discretized circle. Suppose the virtual playing field is 10’ x 10’, discretized into 1” square cells, and the bearing (the angle measured in degrees relative to the optimal goal configuration) is discretized into 60 allowable values.  

NOTE : following needs to be updated to reflect actual playing field size and actual angle discretization used.  

The number of configurations is 1 (cell/inch^2) x 6.5 (feet) x 12 (inch/foot) x 13.5 (feet) x 12 (inch/foot) * 360 (degrees/circle) = 4,635,720.  

This is the number of rows in the lookup table. 

Each row contains:
* Key: x, y, heading (2 short ints, 1 int) = 4 bytes
* Path: 
  * Turn type : char = 1 byte
      * Four turn types: lh, rh, straightline, quickturn.
  * r : turning radius (2 byte float)
  * rotation : for quickturn (2 bytes)
  * Key : key of next waypoint = 4 bytes
  * Dist : distance to next waypoint or goal ( 2 bytes)

15 bytes * 5.5 million rows =  83 MB x 2 tables = 176 MB total.

This would need to utilize two tables, one for the north peg closest to alliance station, and one for the two side pegs.


# Results
See file [results.txt](https://github.com/pluteski/first2017mp/blob/master/results.txt) in this github repo for most recent full results.

See the IPYNB files (e.g., [sample_trajectories.ipynb] in this github repo for additional visualizations (e.g., [sample_trajectories.ipynb](https://github.com/pluteski/first2017mp/blob/master/sample_trajectories.ipynb)) and simulation results (e.g., [test.ipynb](https://github.com/pluteski/first2017mp/blob/master/test.ipynb)).

# Example summary stats from an actual run
`MarkP-MacBook-Pro:motionplanning mark$ python motion_planner.py --dev`  
`2017-02-20 18:21:32,355 - INFO - Running motion_planner.py`  
`Running dev code block`  
`Loading config file from stage4.pickle`  
`Loading unreachables from unreachables.pickle`  
`2017-02-20 18:25:37,333 - INFO - Total number of reachable states:       2498840`  
`2017-02-20 18:25:44,046 - INFO - Num stage1 paths :   130239`  
`2017-02-20 18:25:44,046 - INFO - Num stage2 paths :  1413357`  
`2017-02-20 18:25:44,046 - INFO - Num stage3 paths :   797128`  
`2017-02-20 18:25:44,046 - INFO - Num stage4 paths :   192883`  
`2017-02-20 18:25:46,423 - INFO - Num stage1 / lh  :   127000`  
`2017-02-20 18:25:46,423 - INFO - Num stage1 / rh  :     3239`  
`2017-02-20 18:25:50,197 - INFO - Num stage2 / lh  :   651182`  
`2017-02-20 18:25:50,197 - INFO - Num stage2 / rh  :   762175`  
`2017-02-20 18:25:53,092 - INFO - Num stage3 / lh  :   797128`  
`2017-02-20 18:25:53,092 - INFO - Num stage3 / rh  :        0`  
`2017-02-20 18:25:55,902 - INFO - Num stage4 / fwd :     1832`  
`2017-02-20 18:25:55,902 - INFO - Num stage4 / rev :   191051`  
`2017-02-20 18:25:57,336 - INFO - Number of states having a path:         2533607`  
`2017-02-20 18:25:57,336 - INFO - Number of these that are unreachable:         0    (Should be 0)`  
`2017-02-20 18:25:59,619 - INFO - Number reachable states lacking path:      7977`  
`2017-02-20 18:25:59,619 - INFO - Percent reachable states having path:      99.7`  
`elapsed 4.5`  

Appendix
http://ompl.kavrakilab.org/OMPL_Primer.pdf

Probabilistic Roadmaps (PRM) and Rapidly Exploring Random Trees (RRT)
These are more suitable for single-query application but still instructive because some of the same concepts are involved during planning and optimization stages.
From High-Level Tasks to Motion Planning

[1] http://www.kavrakilab.org/publications/plaku2008from-high-level-tasks.pdf
[2] http://ompl.kavrakilab.org/planners.html
[3] http://www.kavrakilab.org/robotics/kpiece.html : tutorial with some intuitive visuals

Motion planners generally fall into two types: geometric and control-based. 
Geometric planners only accounts for the geometric and kinematic constraints of the system. It is assumed that any feasible path can be turned into a dynamically feasible trajectory. [2]
A control-based planner is suitable if the system under consideration is subject to differential constraints. These planners rely on state propagation rather than simple interpolation to generate motions. [2]

“ The overall objective is to enable robots to automatically plan the low-level motions needed to accomplish assigned high-level tasks.” [1]

“Solution paths obtained in simulation by motion planners that do not take into account robot dynamics but consider only geometric models cannot be easily followed by the robot in the physical world. It is in general difficult and an open problem to design feedback controllers that can convert a geometric solution path into low-level hardware commands that enable the robot to follow the geometric path and thus accomplish the assigned task in the physical world.” [1]

Aside : It makes sense to integrate the two models somehow. It seems to me that this will need to be done at some point.  Either the high-level and low-level models are integrated offline, so that the desired motion control trajectory (the sequence of motor control instructions) can be queried in real-time. Or, the robot will need to be able to convert a geometric trajectory into the sequence of motor control instructions. 

In the first stage, motion planning takes place in the simplified high-level and discrete geometric model. In the second layer, motion planning is based on the full low-level model of the robot and the physical world. The high-level discrete planning in the first layer guides the low-level motion planning in the second layer during the search for a solution, greatly reducing the search space and making it more feasible to utilize a control-based planning planner.

See also: Q learning

Problem statement

To simplify the problem I’m only considering the two-dimensional go-to-goal objective of moving a bot from an arbitrary position on the field to a goal in a configuration that allows it to easily deposit the gear on the peg.  Given an x,y coordinate, with some bearing θ , where the goal is placed at coordinate x=0, y=0, provide a trajectory that moves the bot to a configuration (x,y,θ) that lies within some predefined range of locations and angles. For now let θ=0 be defined as the angle where the bot is facing the peg head on.

Further, the configuration space, including obstacles are fixed.  This means that this assumes that other than the fixed obstacles (walls, goal dividers) there is a clear path towards goal.  

Desirable solutions:
One solution is to provide a lookup table or function which for any value of (x,y,θ), gives the entire trajectory for reaching the goal, 
This assumes that the trajectory can easily be transformed by the bot into a sequence of commands, where each command is a delta voltage for each motor (ΔVL, ΔVR).
The size of the configuration space will require compressing the table into a compact format, say by fitting each trajectory with a cubic spline, then storing in a compact file format that can be read quickly without decompressing.
The lookup table can also be used to train a function approximator. 
A second solution is to provide a function which for any value of (x,y,θ), gives a short trajectory. This may not be the full trajectory, but is guaranteed to move the bot towards the goal down an optimal path.
This might allow further file compression because instead of allowing all trajectories (all possible cubic splines of arbitrary length), the available trajectories would be constrained to a predefined dictionary.
Because this may not be able to provide the full trajectory it will be crucial to be able to know how long it takes for sensors to provide accurate positioning data.
The third solution is to provide a function which for any value of (x,y,θ) gives the command (ΔVL, ΔVR), that move the bot towards the goal ideally down the optimal path. In this case the solution does not need to be transformed by the robot and can be used directly as input to the motors.
Geometric models
The two that seem to be most popular in actual use are PRM and RRT.  The RRT seems to be favored where a path needs to be calculated in real-time.  The PRM seems to be favored for storing trajectories in a model that can be queried quickly. 
The PRM
The PRM is suitable for multi-query planning: build a roadmap of the entire environment that can be used for multiple queries.  This means that the roadmap can be precalculated offline then referenced for real-time motion planning. 

This approach decouples collision checking and planning, by “first sampling the configuration space. Each sample corresponds to a possible placement of the robot in the workspace. If the placement does not result in a collision, then the sample is considered valid and it is added to the roadmap.” [1]  This sample can be based on a simple uniform distribution.

During a second step, neighboring roadmap samples are connected via simple paths that avoid collisions with obstacles. 

Finally, for each initial configuration the motion-planning problem is then solved by using graph search to find a path between the initial and goal configurations. 

The RRT and EST
These are space-filling trees that rapidly find a path to goal while avoiding obstacles. The rapidly exploring random tree (RRT) “pulls” the tree toward the unexplored parts of the configuration space by extending the tree toward random samples. The expansive space tree (EST) “pushes” the tree to unexplored parts of the configuration space by sampling points away from densely sampled areas. RRT and EST can be combined with PRM and are useful for control-based planning, even if dynamic pathfinding isn’t required, because these make PRM much more efficient.

See for example : http://ompl.kavrakilab.org/planners.html#control_planners

Control-based Models
Solution paths obtained by motion-planning methods that solve the generalized mover’s problem may not be easily executed by the robot in the physical world. [1] 

We shall assume that motions of our robot are governed by dynamics that impose constraints on curvature.  This simplifies matters by ignoring velocity and acceleration.  

“The execution of a solution path obtained in simulation requires the design of feedback controllers that can convert the simulated motions into low-level hardware commands. The design of feedback controllers is a laborious and challenging task, since it depends on the robot dynamics and the interaction of the robot with the environment.” [1]

So that the produced motions obey the physical constraints of the robot, we either need to have feedback controllers that can easily follow simple geometric paths, or else we need to incorporate robot dynamics directly into motion planning.  I think there is a happy medium here where we ignore some dynamic (most aspects of acceleration and velocity) while enforcing some kinematics strictly (curvature) and heavily penalizing others that we suspect are wasteful (reversing direction).

The configuration space is augmented with new parameters necessary to express the robot dynamics. Motion planning then takes place in this augmented configuration space. Such trajectories are generally computed by propagating the robot dynamics forward in time. 

“It is typical for sampling-based planners to spend more than 90% of their computation performing forward propagation” [3]. 

KPIECE is a tree-based algorithm specifically designed for use with physics-based simulation. It reduces runtime and memory requirements by making better use of information collected during the planning process to decrease the amount of forward propagation the algorithm needs.


Hybrid
This article gives a clear succinct overview of the various approaches and explains state lattice-based planning fairly well at a conceptual level.
http://www.sciencedirect.com/science/article/pii/S0968090X15003447

Plan Representation
Spline interpolation
Smoothing of Motion Planning Trajectories using B-Splines




Figure: x,y of unexplored 
These will be filled in using a simple forward planner stage.

