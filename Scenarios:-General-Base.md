#Scenarios: General Base
The following scenarios describe some examples to send queries and give a hint for their order. In the scenarios we will not state the full URI because we assume you will prefix all your requests with appropriate scheme, typically http, the domain, eventually a port and also your context path.
In the following steps, the account, the organisation and its associated API key are those, which were created in the [[first scenario|Scenario_1: Creating an Account, Organisation, Roles, a Player and a PlayerGroup]]. Let’s assume that the API Key “_24bc004f-08ef-413d-988f-b2ca8cc39936_” was returned afterwards the creation of the organisation.

Eg.: `http://localhost:8080/gamification_engine`

Otherwise if you wish to test the gamification engine now you can use also the following URL as a base for some queries. All data will be deleted after period of time.

http://wildfly.dev.iui.interactivesystems.info/gamificationengine

The base upon the following scenario is: One manager of the company EnjoyableWork, John Doe, wants his employees to work with a new application to gamify operating processes and everyday tasks like taking out the trash or keeping the sweetness reserve up-to-date. 