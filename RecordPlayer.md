# The RecordPlayer package allows you to play bundled sound effects with ease. 

## Usage
How to use the class

### Create RecordPlayer Object
To begin simply create a new ```RecordPlayer``` object inside your ```runOpMode()``` function.
**NOTE**: Please make sure to pass it the app context from the ```hardwareMap.appContext```
```java
RecordPlayer recordPlayer = new RecordPlayer(hardwareMap.appContext);
```
### Get sound effect names
Then use ```recordPlayer.getSounds();``` to get an array of strings that contain all of the names

### Play a sound effect
Finally to play the sound effect use 
```java
recordPlayer.playSound("ss_bb8_up");
``` 
which will play the "ss_bb8_up" sound effect. **NOTE**: Make sure that it is being passed a name that is inside the ```recordPlayer.getSounds()``` list