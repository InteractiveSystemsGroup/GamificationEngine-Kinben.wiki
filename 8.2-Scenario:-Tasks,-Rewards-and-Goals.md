#Scenario 2: Tasks, Rewards and Goals
The manager John Doe wants to motivate his employees to keep clean the kitchen in the company. For this he decides to create some tasks: Take out the trash, dispose out of date food of the fridge, keep clean the kitchen worktop and clear out the dishwasher regularly. All these tasks can be set tradeable so that every of these tasks can be put on the marketplace. Attention has to be paid to the point that John has also to indicate who is allowed to do this task. Some or only one task can be connected to a goal so that the player who completes the goal can earn the associated rewards for it.

So in the first example two tasks are created, afterwards two rewards and a goal to which these two tasks are associated.

###Task
Example: To create a task for taking out the trash the first request can be used. Because this task can be offered on the marketplace the parameter tradeable is set to true. Furthermore to indicate which roles are allowed to fulfil this task the ids of former created roles can be used: “1” (manager), “2” (administration secretary) and “3” (programmer). With the same roles the second request can be used to create a task for clearing out the dishwasher.

`POST`

`1.`

`/task/?name=Take+out+the+trash!&description=Take+out+the+trash+to+the+garbage+bin+in+the+inner+courtyard.&tradeable=true&roleIds=1,2,3&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`2.`

`/task/?name=Dishwasher+clean+up&description=Clear+the+dishwasher+out+and+place+the+dishes+in+the+cupboards&tradeable=true&roleIds=1,2,3&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>name</td>
        <td>The name of the task.</td>
    </tr><tr>
        <td>[description]</td>
        <td>A description for the task and the order how to fulfill it.</td>
    </tr><tr>
        <td>[tradeable]</td>
        <td>This parameter represents if a task can be traded in the marketplace. The default value is false.</td>
    </tr>
     <tr>
        <td>roleIds</td>
        <td>The task can be completed by players who have one of the declared roles separated by commas.</td>
    </tr>
    <tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>


###Complete a task
Example: If Max (with player id “2”) takes out the trash and completes the Task (id “1”) the following request can be done. The date and time when the task was finished is also needed.

`POST`

`/task/1/complete/2?finishedDate=2014-02-19+13:21&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>id</td>
        <td>The id of the task which is completed.</td>
    </tr><tr>
        <td>playerId</td>
        <td>The player who has completed the task.</td>
    </tr>
    <tr>
        <td>[finishedDate]</td>
        <td>Optional the date when the task was completed.
    </tr>
    <tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###Rewards
To get all possible types for a reward the following request can be used:

`GET`

`/reward/types?apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

Example: With the first request a reward with 1000 points is created, this can be also done with coins by using “Coins” as the parameter type instead of “Points”. The second request is used to create a badge with the name Master of Housework which can be earned only once.

`POST`

`1.`

`/reward/?type=Points&name=Many+many+points&amount=1000&description=Earn+1000+points+for+hard+work&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`2.`

`/reward/?type=Badge&name=Master+of+Housework&icon=http://examplePath.png&description=You+have+cleaned+the+kitchen+very+well.+You+are+qualified+to+be+a+kitchen+fairy&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>type</td>
        <td>The type of rewards which will be created. Possible rewards are: Achievement, Badge, Coins, Points, ReceiveLevel.</td>
    </tr><tr>
        <td>name</td>
        <td>The name of the reward.</td>
    </tr>
    <tr>
        <td>amount</td>
        <td>The amount of points or coins. When a badge or an achievement is created this parameter isn’t used.</tr>
    <tr>
        <td>[icon]</td>
        <td>The url path for an image. This parameter is used for a badge or an achievement.</td>
    </tr>
<tr>
        <td>[description]</td>
        <td>The description for the reward.</td>
    </tr>
<tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###GoalRule
Example: For every goal a rule is needed to define when a goal is completed. For this in the first request a taskrule is created by defining a DoAllTaskRule so that both tasks take out the trash (task id “1”) and clear out the dishwasher (task id “2”) have to be done to fulfil the goal. If only one of these two tasks has to be completed the parameter is _DoAnyTasksRule _instead of _DoAllTaskRule_. The second request creates a pointsrule which is fulfilled as soon as the player reaches the amount of the given 200 points. This could also be right after fulfilling a taskrule if this rule has a reward of points that helps to reach this amount.

`POST`

`1.`

`/rule/task?type=DoAllTasksRule&name=Clean+the+kitchen&description=Take+out+the+trash+as+well+as+clear+out+the+dishwasher+to+tidy+up+the+kitchen.+Thank+you+very+much!&tasks=1,2&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>type</td>
        <td>Represents the type of a task rule. This can be DoAllTaskRule or DoAnyTasksRule. To fulfill DoAllTaskRule every task has to be completed, for DoAnyTasksRule only one task.</td>
    </tr><tr>
        <td>name</td>
        <td>The name of the rule.</td>
    </tr>
    <tr>
        <td>[description]</td>
        <td>A detailed description for the rule.</tr>
    <tr>
        <td>tasks</td>
        <td>The id of the tasks which have to be completed to fulfill the rule.</td>
    </tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

`2.`

`/rule/point?name=200+Points&description=Reach+200+points+to+fulfil+the+goal&points=200&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>name</td>
        <td>The name of the rule.</td>
    </tr>
    <tr>
        <td>[description]</td>
        <td>A detailed description for the rule.</tr>
    <tr>
        <td>points</td>
        <td>The amount of points which should be reached.</td>
    </tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###Goal
Example: A Goal can comprise one or several tasks. To create a goal “Angel of cleanliness” for the two tasks take out the trash (task id “1”) and clear out the dishwasher (task id “2”) the id of the former created Goalrule is needed as well as the ids of rewards which can be earned when the goal is completed. This goal is an example for a goal that can’t be accomplished by a group.

`POST`

`1.`

`/goal/?name=Angel+of+cleanliness&repeatable=true&ruleId=1&rewardIds=1,2&roleIds=1,2,3&groupGoal=false&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`2.`

`/goal/?name=Angel+of+cleanliness&repeatable=true&ruleId=1&rewardIds=1,2&roleIds=1,2,3&groupGoal=false&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>name</td>
        <td>The name of the goal.</td>
    </tr>
    <tr>
        <td>[repreatable]</td>
        <td>This parameters states if a goal can be fulfilled more than one time.</tr>
    <tr>
        <td>ruleId</td>
        <td>The rule which has to be fulfilled to reach the goal.</td>
    </tr>
<tr>
        <td>rewardIds</td>
        <td>All rewards which can be obtained when all tasks of the goal are fulfilled separated by commas.</td>
    </tr>
<tr>
        <td>[roleIds]</td>
        <td>Only players with one appropriate role can fulfill the goal and get its rewards separated by commas.</td>
    </tr>
    <tr>
        <td>[groupGoal]</td>
        <td>Defines if a goal can be completed by a group. The default value is false.</td>
    </tr>
  <tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>
