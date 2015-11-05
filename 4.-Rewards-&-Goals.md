#4. Rewards and Goals

Until a player can award a reward he/she has to fulfil all tasks which are defined in the goal rule to complete a goal. In [[Scenario_2|Scenario_2: Tasks, Rewards and Goals]] some rewards, two different rules to complete a goal (a task rule and a points rule) and a goal are created exemplary.

##Rewards
A Reward will be awarded in dependent of the goal for a group or one person after a person fulfilled a task. You can choose one or more of the following rewards for a task: A permanent reward like a badge or achievement which can be obtained only once. The other possibility is to award a volatile reward such as coins, points or a particular level which can be changed by getting for example more coins or decrease by giving a bid for an offer in the marketplace. 
Ancillary all possible types for creating a reward, all already created rewards for one particular organisation or with the associated id only one specific reward can be requested. For all rewards the name and description can be changed after they have been created. Dependent on the reward has an image or an amount of points respectively coins these attributes can be also changed

##Goalrule
With a Goalrule can be defined which tasks and if all or only one task have to be fulfilled to reach a goal and obtain the rewards for it. When a goal rule is fulfilled the goal is added to the player’s list of finished goals. If the goal can also be done by a group it is also added to its list of finished goals. There are two types of rules that can be defined: a TaskRule or a PointsRule.

_TaskRule:_ A TaskRule defines the combination of tasks. So for a defined sample of tasks either all of them have to be fulfilled (type: DoAllTaskRule), so this corresponds an AND-expression, or only one of a specific selection, which is like an OR-expression (type: DoAnyTasksRule).

_PointsRule:_ A PointsRule specify to reach a certain amount of points. If the player collected all needed points for example by executing tasks, the rule is completed. So every time the player receives points it is checked if one PointsRule is fulfilled.

All created rules which are created in the context of one specific organisation can be requested with the appendant api key. With the given id also a particular rule can be requested, also for example to change some attributes like the name, the description or, if it is a PointsRule, the amount of points which has to be reached. 

##Goal
A Goal comprises one or more tasks and has to be completed if the player wants to earn the connected awards. To create a goal some already created components are needed. So the condition when a goal is completed is defined in the goal rule and the connected tasks. Who can complete a goal is defined by the role for a player and whether it can be done by a group. It is also possible to define whether a goal is repeatable so that the player can complete the tasks and obtains its coins and points as rewards again. 
All goals that are associated with the organisation can be requested or like the elements before only one specific goal, if the correspondent id is used. The name, the associated rewards and also the rule for completion can be changed as well as the indication if the goal is repeatable or a goal that can be reached by a group. Is is also possible to change the roles so different people can complete the goal. 
