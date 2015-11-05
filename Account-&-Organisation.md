#1. Set up an account and organisation profile
To use Kinben, an account and an organisation profile is needed to get an API key. This API key is then used for all following queries.

An example for creating an account and organisation is given in [[Scenario_1|Scenario_1: Creating an Account, Organisation, Roles, a Player and a PlayerGroup]].

##Account
At the beginning you need to create an account for at least one manager or developer. For this, an unique email address and password are mandatory but the email address must not be already used in the database. Optionally you can also specify the first and last name. It is possible to change the password, the first name or last name at a later point of time. In addition to creating an account another possible request is to get the created account but only with the correct credentials.

##Organisation
An organisation represents for example a specific company or an association which represents a group of people belonging together and which are participating in the gamification process. For each organisation, an API key is generated which is needed for all further interactions because all database entries are associated with this unique key and so with the respective organisation. When an organisation is created it has to be connected with an account. So the account’s unique email address and its appropriate password are parameters. At this time the creator is added to the list of managers of the organisation object. Later further managers can be added by a PUT-request. A manager can be a developer or a person with high responsibility on the company. Ancillary creating an account it is possible to get all organisations which are associated with the given credentials or when an id is also given, only the specific organisation. By this request the email and password are checked and the request is only done if this combination is correct.
