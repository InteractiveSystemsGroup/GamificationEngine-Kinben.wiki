#Scenario 3: The Marketplace
On the marketplace a player can offer her/his own tasks with a prize which can be earned by the player who fulfills this task. For example Jane (player id “1”) has no time to take out the trash but doing so is urgent because there is no room for any additionally trash and the kitchen should not smell of the kitchen waste. So she can offer the task “Take out the trash” (task id “1”) on the marketplace and gives an initial prize of 50 coins for doing this task. John also disturbs the trash in the kitchen but he has meetings all day long and because of that also no time. So he makes a bid with 30 coins and the prize for fulfilling the task is raised by this amount. Max (player id “2”) sees the offer on the marketplace and the prize of 80 coins. He takes out the trash and earns the prize. 

###Marketplace
Example: If no marketplace exists already for the organisation a marketplace can be created by using the following request:

`POST`

`/marketPlace/market/?apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###Offer
Example: Jane creates an Offer with the task “Take out the trash” (task id “1”) and gives an end date for the offer and a deadline until the task should be done by the latest. In the database is also stored who made the offer so if the offer is stopped the player retrieve his bidden coins.

`POST`

`/marketPlace/offer?name=Please+free+the+kitchen+of+the+trash&endDate=2014-02-02+14:16&prize=50&taskId=1&deadLine=2014-02-19+17:50&roles=1,2,3&marketId=1&playerId=1&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>name</td>
        <td>The name of the offer.</td>
    </tr><tr>
        <td>[endDate]</td>
        <td>The date when the offer ends.</td>
    </tr><tr>
        <td>prize</td>
        <td>The initial bid for this offer. The same or other players can raise it by making additional bids.</td>
    </tr><tr>
        <td>taskId</td>
        <td>The task which should be connected with the offer. For this the task has to be tradeable.</td>
    </tr><tr>
        <td>[roles]</td>
        <td>The offer can be completed by players who have one of the declared roles separated by commas.</td>
    </tr><tr>
        <td>[deadLine]</td>
        <td>The date when the task should be done at the latest.</td>
    </tr><tr>
        <td>marketId</td>
        <td>The marketplace where the offer is available.</td>
    </tr><tr>
        <td>playerId</td>
        <td>The player who has made the offer.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###Making a Bid
Example: The manager John Doe (assume player id “3”) can make a bid for Jane’s offer to raise the motivation for someone of the colleagues to do the task. By the following request John makes a bid and raise the offer by 30 coins to 80. 

`POST`

`/marketPlace/bid?playerId=3&offerId=1&prize=30&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>playerId</td>
        <td>The player who makes a bid for the offer.</td>
    </tr><tr>
        <td>offerId</td>
        <td>The offer for which the bid is made.</td>
    </tr><tr>
        <td>prize</td>
        <td>The amount of the bid. By making this bid the former prize is raised.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###Complete an Offer
Example: Max decides to take out the trash and to earn the prize. This can be done by the following request, with Max player id “2”. 

`POST`

`/marketPlace/1/compOffer?playerId=2&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>id</td>
        <td>The id of the offer which is completed.</td>
    </tr><tr>
        <td>playerId</td>
        <td>The player who has completed the task of the offer.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

