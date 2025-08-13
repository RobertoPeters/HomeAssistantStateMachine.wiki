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

todo