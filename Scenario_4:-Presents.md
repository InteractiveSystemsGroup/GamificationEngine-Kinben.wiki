#Scenario 4: Presents
Presents can be used to please colleagues respectively other players in the gamification application. For example Jane wants to send Max a little message to thank him for helping with a little computer problem. She can decide to send him a little text message or a message with an image like a picture of her working computer.
 
###Create a Present
Example: Before Jane can send the present to Max she has to create it. In the first request she creates a little thank to Max with a text message. The second request shows the possibility for message with an image by using a fictitious path for the image. In the next step this present is sent to Max by defining him as a receiver of the present (player Id “2”).

`POST`

`1.`

`/present/textMessage/?playerId=1&receiverIds=2&content=Thank+you+for+your+help!&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

`2.`

`/present/imageMessage/?playerId=1&receiverIds=2&imagePath=http://messageExample.jpg&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

Parameters for a text message:
<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>playerId</td>
        <td>The player who is the sender of the present.</td>
    </tr><tr>
        <td>receiverIds</td>
        <td>The players who are the receivers of the present separated by commas.</td>
    </tr><tr>
        <td>[content]</td>
        <td>The text of the message.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

Parameters for a message with a little image:
<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>playerId</td>
        <td>The player who is the sender of the present.</td>
    </tr><tr>
        <td>receiverIds</td>
        <td>The player who are the receivers of the present separated by commas..</td>
    </tr><tr>
        <td>imagePath</td>
        <td>The URL for the image path so that an image can be sent with the image message.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>

###Send a Present
Example: With the following request Jane’s present (the text message) is sent to Max. So this message arrives at Max’s Board for presents where he can see all his presents.

`POST`

`/present/send/?presentId=1&apiKey=24bc004f-08ef-413d-988f-b2ca8cc39936`

<table>
    <tr>
        <td><b>Parameter</b></td>
        <td><b>Purpose</b></td>
    </tr>
    <tr>
        <td>presentId</td>
        <td>The present which is sent.</td>
    </tr><tr>
        <td>apiKey</td>
        <td>The API key which was generated for the organisation.</td>
    </tr>
</table>