# Introduction
Clients are means of interacting with the outside world. This can either be by a user or an external application like MQTT or Home Assistant.
You can add clients by selecting the Clients in the menu and press the [Add Client] button

<img width="721" height="492" alt="image" src="https://github.com/user-attachments/assets/c6ef17c8-8d20-4009-a055-ecad486532bd" />

Depending on the client type you see different properties. But for all client types you need to enter a name and select if the client is enabled or not. Note that the name should be unique.
Each client can have a list of commands it can perform. E.g. the Timer client has the command 'start' and 'stop'. These commands are explained for each client type.

## Creating variables
Hasm has one generic method to create a variable. However, there are client type specific helper method to create a variable.
The system method to create a variable is:
```
createVariableOnClient(name, clientId, isAutomationVariable, persistant, data, mockingOptions)
```
Where:
- name (text) is the name of the variable
- clientId (number) is the id of the client (see getClientId)
- isAutomationVariable (bool) tells if the variable is global (false) or local for automation (true)
- persistant (bool) tells if the variable should be stored so it will have this value on restart
- data (text). Its meaning depends on the client type (optional)
- mockingOptions (array) is a list of values that can be used for mocking its value (optional)
Return value is the id of the variable

# Client Type: Generic

<img width="584" height="462" alt="image" src="https://github.com/user-attachments/assets/9d4f7d20-544d-4da0-be71-b03521de1edc" />


This client is the most basic client and can only hold variables.

## Creating variables
Data in createVariableOnClient is the initial value of the variable. This can be _null_.
Examples:
```
var variableId = createVariableOnClient('demoVar', genericClientId, true, true, 10, [0, 10])
var variable2Id = createGenericVariable('demoVar2', 'on', ['on','off'])
```


# Client Type: Timer

# Client Type: HomeAssistant

# Client Type: Mqtt

# Client Type: SqliteDatabase
