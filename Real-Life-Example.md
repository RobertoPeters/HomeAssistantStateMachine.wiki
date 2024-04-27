Below a real life example is explained.

## User Story
We have a light of which we can control the brightness and we have a motion and illuminance sensor.
We want the light automatically turned on when there is motion and it is dark.
The light should stay on as long there is motion detected.
The light should stay on for 1 minute after no motion is detected
After the 1 minute of mo motion, the light should dim for 10 seconds (to warn the user)
After the 10 seconds and no motion, the light will turn off.

During this secuence;
if there is motion, the light should be turned to hight brightness if the light has been dimmed
If the light is turned off manually, the sequence should stop.

## Creating the State Machine

We create the state machine;

![image](https://github.com/RobertoPeters/HomeAssistantStateMachine/assets/5654611/6c142a62-c235-4c7a-8533-659c1aa9cab2)


In the Pre Start Action we are not only creating the HA variables for sensors and light, but also helper functions that should help us maintaining the state machine;

```
var haClient = null; //there is only one HAClient

createHAVariable(haClient, 'motion', 'binary_sensor.hue_motion_sensor_1_motion_3')
createHAVariable(haClient, 'illuminance', 'sensor.hue_motion_sensor_1_illuminance_3')
createHAVariable(haClient, 'light', 'light.hal')

//light brightness
var lightOff = 0
var lightHigh = 80
var lightLow = 20

//timer values
var lightHighTimer = 60 //the timer after no motion is detected
var lightLowTimer = 10 //the timer after the light is dimmed (to warn the person)

function motionDetected()
{
  return getHAVariable(haClient, 'motion') == 'on'
}

function lightOn()
{
  return getHAVariable(haClient, 'light') == 'on'
}

function isDark()
{
  return getHAVariable(haClient, 'illuminance') <= 4
}

function setLight(brightness)
{
  if (brightness <= 0)
  {
     haClientCallServiceForEntities(null, 'light', 'turn_off', ["light.hal"])
  }
  else
  {
     haClientCallService(null, 'light', 'turn_on', { "entity_id": "light.hal", "brightness_pct": brightness})
  }
}
```

Now we can add states and connect them with transitions.
The total state transition diagram can look as follows;

![image](https://github.com/RobertoPeters/HomeAssistantStateMachine/assets/5654611/8e1bf792-becf-4237-a924-2207f196be0f)


The state [Start] is left empty, but marked as type 'Start'. So, this will be the entry state of the state machine.
Next you see the transition to [LightOffAndNoMotion].

![image](https://github.com/RobertoPeters/HomeAssistantStateMachine/assets/5654611/2f31b8ad-6000-4f06-b005-ea2da8047ff6)

Below you see the export of the complete example.

```
{
"Enabled": true,
"Id": 2,
"Name": "Light Hallway Frontdoor",
"PreScheduleAction": null,
"PreStartAction": "var haClient = null; //there is only one HAClient\n\ncreateHAVariable(haClient, 'motion', 'binary_sensor.hue_motion_sensor_1_motion_3')\ncreateHAVariable(haClient, 'illuminance', 'sensor.hue_motion_sensor_1_illuminance_3')\ncreateHAVariable(haClient, 'light', 'light.hal')\n\n//light brightness\nvar lightOff = 0\nvar lightHigh = 80\nvar lightLow = 20\n\n//timer values\nvar lightHighTimer = 60 //the timer after no motion is detected\nvar lightLowTimer = 10 //the timer after the light is dimmed (to warn the person)\n\nfunction motionDetected()\n{\n  return getHAVariable(haClient, 'motion') == 'on'\n}\n\nfunction lightOn()\n{\n  return getHAVariable(haClient, 'light') == 'on'\n}\n\nfunction isDark()\n{\n  return getHAVariable(haClient, 'illuminance') <= 4\n}\n\nfunction setLight(brightness)\n{\n  if (brightness <= 0)\n  {\n     haClientCallServiceForEntities(null, 'light', 'turn_off', [\"light.hal\"])\n  }\n  else\n  {\n     haClientCallService(null, 'light', 'turn_on', { \"entity_id\": \"light.hal\", \"brightness_pct\": brightness})\n  }\n}",
"States":
    [
        {
        "Description": null,
        "EntryAction": null,
        "Id": 223,
        "IsErrorState": false,
        "IsStartState": true,
        "Name": "Start",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":487,\"Y\":26}"
        },
        {
        "Description": null,
        "EntryAction": null,
        "Id": 224,
        "IsErrorState": false,
        "IsStartState": false,
        "Name": "LightOffAndNoMotion",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":483,\"Y\":261}"
        },
        {
        "Description": null,
        "EntryAction": "setLight(lightHigh)\ncreateTimer('lightOn', 3)",
        "Id": 225,
        "IsErrorState": false,
        "IsStartState": false,
        "Name": "TurningLightOn",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":489,\"Y\":454}"
        },
        {
        "Description": null,
        "EntryAction": null,
        "Id": 226,
        "IsErrorState": false,
        "IsStartState": false,
        "Name": "LightOn",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":487,\"Y\":671}"
        },
        {
        "Description": "The light has been turned off manually",
        "EntryAction": null,
        "Id": 227,
        "IsErrorState": false,
        "IsStartState": false,
        "Name": "ManualLightOff",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":1038,\"Y\":414}"
        },
        {
        "Description": null,
        "EntryAction": "createTimer('noMotion', lightHighTimer)",
        "Id": 228,
        "IsErrorState": false,
        "IsStartState": false,
        "Name": "NoMotion",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":485,\"Y\":865}"
        },
        {
        "Description": null,
        "EntryAction": "setLight(lightLow)\ncreateTimer('Warning', lightLowTimer)",
        "Id": 229,
        "IsErrorState": false,
        "IsStartState": false,
        "Name": "WarningLightOff",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":406,\"Y\":1074}"
        },
        {
        "Description": null,
        "EntryAction": "setLight(lightOff)",
        "Id": 230,
        "IsErrorState": false,
        "IsStartState": false,
        "Name": "TurningLightOff",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":232,\"Y\":1211}"
        },
        {
        "Description": null,
        "EntryAction": null,
        "Id": 231,
        "IsErrorState": false,
        "IsStartState": false,
        "Name": "LightOnFailed",
        "StateMachine": null,
        "StateMachineId": 2,
        "UIData": "{\"X\":781,\"Y\":448}"
        }
    ],
"Transitions":
    [
        {
        "Condition": "!motionDetected() && !lightOn()",
        "Description": "light off and no motion",
        "FromState": null,
        "FromStateId": 223,
        "Id": 18,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 224,
        "UIData": "{\"SourcePort\":4,\"TargetPort\":0}"
        },
        {
        "Condition": "motionDetected() && isDark()",
        "Description": "motion and dark",
        "FromState": null,
        "FromStateId": 224,
        "Id": 19,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 225,
        "UIData": "{\"SourcePort\":4,\"TargetPort\":0}"
        },
        {
        "Condition": "getHAVariable(null, 'light') == 'on'",
        "Description": "light on",
        "FromState": null,
        "FromStateId": 225,
        "Id": 20,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 226,
        "UIData": "{\"SourcePort\":4,\"TargetPort\":0}"
        },
        {
        "Condition": "getHAVariable(null, 'light') == 'off'",
        "Description": "light off",
        "FromState": null,
        "FromStateId": 226,
        "Id": 21,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 227,
        "UIData": "{\"SourcePort\":2,\"TargetPort\":4}"
        },
        {
        "Condition": null,
        "Description": null,
        "FromState": null,
        "FromStateId": 227,
        "Id": 22,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 223,
        "UIData": "{\"SourcePort\":0,\"TargetPort\":2}"
        },
        {
        "Condition": "!motionDetected()",
        "Description": "no motion",
        "FromState": null,
        "FromStateId": 226,
        "Id": 23,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 228,
        "UIData": "{\"SourcePort\":4,\"TargetPort\":0}"
        },
        {
        "Condition": "getHAVariable(null, 'light') == 'off'",
        "Description": "light off",
        "FromState": null,
        "FromStateId": 228,
        "Id": 24,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 227,
        "UIData": "{\"SourcePort\":2,\"TargetPort\":4}"
        },
        {
        "Condition": "timerExpired('noMotion')",
        "Description": "timer expired",
        "FromState": null,
        "FromStateId": 228,
        "Id": 25,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 229,
        "UIData": "{\"SourcePort\":4,\"TargetPort\":0}"
        },
        {
        "Condition": "getHAVariable(null, 'light') == 'off'",
        "Description": "light off",
        "FromState": null,
        "FromStateId": 229,
        "Id": 26,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 227,
        "UIData": "{\"SourcePort\":2,\"TargetPort\":4}"
        },
        {
        "Condition": "timerExpired('Warning')",
        "Description": "timer expired",
        "FromState": null,
        "FromStateId": 229,
        "Id": 27,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 230,
        "UIData": "{\"SourcePort\":4,\"TargetPort\":2}"
        },
        {
        "Condition": null,
        "Description": null,
        "FromState": null,
        "FromStateId": 230,
        "Id": 28,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 223,
        "UIData": "{\"SourcePort\":6,\"TargetPort\":6}"
        },
        {
        "Condition": "motionDetected()",
        "Description": "motion",
        "FromState": null,
        "FromStateId": 228,
        "Id": 29,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 226,
        "UIData": "{\"SourcePort\":6,\"TargetPort\":6}"
        },
        {
        "Condition": "motionDetected()",
        "Description": "motion",
        "FromState": null,
        "FromStateId": 229,
        "Id": 30,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 225,
        "UIData": "{\"SourcePort\":6,\"TargetPort\":6}"
        },
        {
        "Condition": "timerExpired('lightOn')",
        "Description": "timer expired",
        "FromState": null,
        "FromStateId": 225,
        "Id": 31,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 231,
        "UIData": "{\"SourcePort\":2,\"TargetPort\":6}"
        },
        {
        "Condition": null,
        "Description": null,
        "FromState": null,
        "FromStateId": 231,
        "Id": 32,
        "StateMachine": null,
        "StateMachineId": 2,
        "ToState": null,
        "ToStateId": 223,
        "UIData": "{\"SourcePort\":0,\"TargetPort\":2}"
        }
    ]
}
```

