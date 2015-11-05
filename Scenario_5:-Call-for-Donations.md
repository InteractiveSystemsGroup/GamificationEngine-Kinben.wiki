#Scenario 5: Call for Donations
The manager John Doe wants to organise the company’s Christmas celebration and thinks about the location. The celebration can take place at a more expensive restaurant with a nice ambiente or at a considerable cheaper location. To motivate the employees to be productive so they can earn the more expensive location he creates a Call for Donations. So each player in the gamification application can donate already earned coins to reach a given amount. If this amount is reached the purpose of the call for donations is implemented by the responsive manager, in this case John Doe.
Another possibility is to create a call for donations for a charitable organisation. So every player can donate some of her/his coins until the given amount. If this amount is reached the responsible manager can donate a real donation to the charitable organisation perhaps in a similar extent like the call for donations.

#Crreate a Donation
Example: The manager John Doe creates a call for donations named “Christmas Celebration” with a goal of 5000 coins. To reach this amount of coins all employees have to be productive.

`POST`

`/donation/?name=Christmas+Celebration&description=Reach+5000+coins+if+you+want+to+have+a+nice+Christmas+party+in+a+really+nice+location.&goal=5000&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>name</td>
        <td>The name of the call for donations.</td>
    </tr><tr>
        <td>[description]</td>
        <td>The description of the call for donations. Here can be described what happens when the given amount is reached.</td>
    </tr><tr>
        <td>goal</td>
        <td>The amount of coins which should be reached.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###Donate Coins
Example: Jane (player id “1”) has earned some points and wants to donate 20 of her account for the Christmas celebration (id “1”) and 40 coins for the charitable organisation (id “2”). With the first request 20 coins are spent for the first call for donations and with the second one the certain amount for the charitable organisation.

`POST`

`1.`

`/donation/1/donate/1?amount=20&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`2.`

`/donation/2/donate/1?amount=40&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>id</td>
        <td>The id represents the specific call for donations.</td>
    </tr><tr>
        <td>playerId</td>
        <td>The donor.</td>
    </tr><tr>
        <td>amount</td>
        <td>The donation’s amount of coins.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>
