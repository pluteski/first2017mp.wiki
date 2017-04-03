We studied other approaches before settling on the one used here. Several of these are implemented in the python library [http://ompl.kavrakilab.org/OMPL_Primer.pdf](http://ompl.kavrakilab.org/OMPL_Primer.pdf). Others are surveyed in [http://www.kavrakilab.org/robotics/kpiece.html](http://www.kavrakilab.org/robotics/kpiece.html), a tutorial treatment with intuitive visuals.

Most of the most advanced approaches we found that are actually used in car-like autonomous vehicles require real-time motion-planning, which was out of scope for this first-year robotics team. We decided to delve into a so-called "single-query" approach that precalculates a lookup table in advance instead.  This was more likely to be something that could actually be integrated into the final competition robot, and in the case that that was not possible the simulations would be informative to driving strategy. 

# Probabilistic Roadmaps (PRM) and Rapidly Exploring Random Trees (RRT)
These are more suitable for single-query application but still instructive because some of the same concepts are involved during planning and optimization stages.

From High-Level Tasks to Motion Planning

[1] [http://www.kavrakilab.org/publications/plaku2008from-high-level-tasks.pdf](http://www.kavrakilab.org/publications/plaku2008from-high-level-tasks.pdf)
[2] [http://ompl.kavrakilab.org/planners.html](http://ompl.kavrakilab.org/planners.html)
[3] [http://www.kavrakilab.org/robotics/kpiece.html](http://www.kavrakilab.org/robotics/kpiece.html) : tutorial with some intuitive visuals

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

