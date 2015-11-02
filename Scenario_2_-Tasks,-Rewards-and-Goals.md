#Scenario 2: 
John Doe wants to motivate his employees to keep clean the kitchen in the company. For this he decides to create some tasks: Take out the trash, dispose out of date food of the fridge, keep clean the kitchen worktop and clear out the dishwasher regularly. All these tasks can be set tradeable so that every of these tasks can put on the marketplace. Attention has to be paid to the point that John has also to indicate who is allowed to do this task. Some or only one tasks can be connected to a goal so that the player who completes the goal can earn the associated rewards for it. 

So in the first example two tasks are created, afterwards two rewards and a goal to which these two tasks are associated.

###Task
Example: To create a task for taking out the trash the first request can be used. Because this task can be offered on the marketplace the parameter tradeable is set to true. Furthermore to indicate which roles are allowed to fulfl this task the ids of former created roles can be use: 1 (manager), 2 (administration secretary), 3 (programmer). With the same roles the second request can be used to create a task for clear out the dishwasher.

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
        <td>The task can be completed by players who have one of the declared roles.</td>
    </tr>
    <tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>


###Complete a task
Example: If Max (with player id 2) takes out the trash and completes the Task (id 1) the following request can be done. The date and time when the task was finished is also needed.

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

Example: With the first request a reward with 1000 points is created, this can be also done with coins by using “Coins” as the parameter type instead of “Points”. The second request is used to create a badge which can be earned only once.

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