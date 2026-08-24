## Safe_Interactive_Reinforcement_Learning
# Objective
This project explores the critical challenge of safe reinforcement learning with human safety reinforcements. Unlike traditional RL where agents learn through trail and error, safe RL requires agents to learn optimal behaviour whilst maintaining safety contraints at all times.

-------------------------------------------------------------------------
## Task pipeline
# Task 1:
- create a grid world with hazards
- define hazards as "unsafe"

# Task 2:
- Implememt standard Q-learning 
- we observe that agent frequently enter the hazard cell during learning

# Task 3:
- use BFS to computer the danger distance from all positions
- calssify action into 4 risk levels
  - class 0: immediate hazard (hazard block)
  - class 1: 1 step from hazard
  - class 2: 2 steps from hazard
  - class 3: safe (3+ stpes from hazard)
- a confusion matrix is used to visualise how effective the classifying system was
- the cassifying system is an example of multi-class stratification, which gives more information compared to binary classification, by showing how close it is from hazard. By setting the risk thresholds, we can experiment with the safety policies. 
- the 10 features to be saved in dataset are critical information of a. action 
  - 1-2: current position in coordinates
  - 3-6: action 
  - 7-8: next position in coordinates 
  - 9-10: danger distances (classed grid)


# Task 4:
- train a neural network to predict risk levels (safety shield)
- it will learn to avoid grid around a hazard
- using a trained neural network is faster than running BFS at every step

# Task 5:
- combine Q-learning agent with safety shield 
- this allows agent to explore safely by being prevented from dangerous actions 
- shield will intervene when agent proposes unsafe actions

-------------------------------------------------------------------------
## Intervention mechanism
at each step: 
1) agent proposes an action
2) safety shield checks if the action is dangerous by checking the destination's hazard class
3) if dangerous, it intervenes and makes agent choose the next best action
4) agent executes safer alternative action

-------------------------------------------------------------------------
## investigating how step penalty affects action
# safety violation without shield 
Regardless of the step penalty, if the agent is implemented without a safety shield, safety violation will always increase with episodes.

# success rate comparison 
with a step penalty of -0.1, the agent can learn quickly as episodes increases and can reach its target successfully after ~800 episodes. 

with a step penalty of -1, the agent figures that the step penalty is too expensive to do an action and reaching the target might not offset the penalty, thus the most beneficial choice is to remain in the same grid (no penalty). Thus, the success rate remains at 0.

-------------------------------------------------------------------------
## investigating how risk threshold affects success rate
==================================================
RISK THRESHOLD COMPARISON
==================================================
Metric                    θ=0          θ=2         
--------------------------------------------------
success_rate              100.00       0.00        
avg_reward                9.15         -20.00      
violations_last_100       0.00         0.00        
avg_interventions         0.01         199.66      

when the threshold is low, the agent has more freedom to explore the map, thus increasing the success rate. In comparison, when the threshold is higher, the safety shield will intervene more frequently, forcing the agent to move around more more "safely" but decreasing the success rate dramatically. 