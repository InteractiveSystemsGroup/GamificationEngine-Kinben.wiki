#Scenario 1: Creating an Account, Organisation, Roles, a Player and a PlayerGroup
The manager John Doe decides to use Kinben to develop the gamification application. So he needs an account and he has to register the company name to connect it with this account. 
Jane Smith and Max Power are two employees of different departments. Jane works as a secretary’s office while Max is part of the programmer department, so they can have different roles. In this section is shown how an account and organisation is created and connected. Furthermore two players are created for Jane and Max and assigned to a group. 

###Account

Creating an Account for John Doe with the e-mail address _EnjoyableWork[at]example.com_ and the password 123456.

`POST `

`/account/?email=EnjoyableWork@example.com&password=123456&firstName=John&lastName=Doe`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>email</td>
        <td>A unique e-mail address which is connected with the account.</td>
    </tr><tr>
        <td>password</td>
        <td>The password to validate the identity.</td>
    </tr><tr>
        <td>[firstName]</td>
        <td>Optionally can be given a first name for the account.</td>
    </tr><tr>
        <td>[lastName]</td>
        <td>Optionally can be given a last name for the account.</td>
    </tr>
</table>

The parameters “firstName” and “lastName” can be changed with the following query:  
`PUT `

`/account/?email=EnjoyableWork@example.com&password=123456&firstName=James&lastName=Doe`

###Organisation

To create the organisation the e-mail address and account’s password of John Doe are required for authorisation.

`POST `

`/organisation/?name=Enjoyable+Work&email=EnjoyableWork@example.com&password=123456`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>name</td>
        <td>The name of the organisation.</td>
    </tr><tr>
        <td>email</td>
        <td>A unique e-mail address which is connected with the former created account.</td>
    </tr><tr>
        <td>password</td>
        <td>The password to validate the identity.</td>
    </tr>
</table>

###Roles
Because John Doe is a manager of the company and Jane Smith is a member of the company’s administration secretary team there can be created two roles “manager” and “administration secretary” as an example for a specific group of employees. Another possibility is to create one role for each department. Additionally for Max can also be the role “programmer” created.

`POST`

`1.`

`/role/?roleName=manager&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`2.`

`/role/?roleName=administration+secretary&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`3.`

`/role/?roleName=programmer&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>roleName</td>
        <td>The name of a particular role. This can be the name of a department or a particular function.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>


###Player
Jane and Max are two employees of the same organisation and represent two players in the gamification application. To create a player for Jane with Jane’s nickname “Sunny” and the role “2” (administration secretary) you can use the first request. Max’s nickname in the second request is “Superman” and the role “3” (programmer).

`POST`

`1.`

`/player/?nickname=Sunny&password=3456&reference=Jane+Smith&roleIds=2&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`2.`

`/player/?nickname=Superman&password=3456&reference=Max+Power&roleIds=3&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

If Jane wants to have an avatar the next line can be used. For this request the previously returned id “1” of Jane’s player profile is needed. 

`PUT`

`/player/1/attributes/?attribute=avatar&value=https://www.testpath.jpg&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>nickname</td>
        <td>The nickname of a player which can be displayed for other users.</td>
    </tr>
    <tr>
        <td>password</td>
        <td>The user’s password for the application.</td>
    </tr>
 <tr>
        <td>[reference]</td>
        <td>A reference which represents the “real” player in the organisation.</td>
    </tr>
 <tr>
        <td>roleIds</td>
        <td>All ids of roles a player has in the organisation separated by commas.</td>
    </tr>
    <tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###PlayerGroup
Jane and Max can be assigned to a group “Employees” by using their ids “1” and “2” with the following first request. John’s group “Managers” is created with the second request and his player id “3”. Assume, Amber,  another member of the administration secretary, has the player id “4” and can be also added to the group “Employee” with the second request.

`POST`

`1.`

`/playerGroup/?playerIds=1,2&name=Employees&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`2.`

`/playerGroup/?playerIds=3&name=Managers&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`


<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>playerIds</td>
        <td>The ids of all players who belongs to this group.</td>
    </tr>
    <tr>
        <td>name</td>
        <td>The name of the group.</td>
    </tr>
 <tr>
        <td>[logoPath]</td>
        <td>Optionally an image can be used as a logo for the group of players. The default value for this parameter is set to “null”.</td>
    </tr>
 <tr>
        <td>roleIds</td>
        <td>All ids of roles a player has in the organisation separated by commas.</td>
    </tr>
    <tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>