PROGRAM DEFINITION

# List of the inputs,outputs of the system and represent black box model:

|sl no.|Inputs|Outputs|
|------|------|-------|
|1.|Energy-Electrical energy|Energy-sound energy|
|2.|Data-User input|Data-music notes/tunes|

                                 BLACK BOX


![black box](https://user-images.githubusercontent.com/47131115/52989533-da2a0080-3429-11e9-86eb-7fbccd22d72e.PNG)








# List of functions and sub-functions of the system:

|sl no.|functions|sub-functions|
|------|---------|-------------|
|1.|Controlling remotely  |Turning the robot ON/OFF,play, and pause,selecting the saved tune|
|2.|Notification|Detection of the touch,Response to the touch|
|3.|Playing the music|Receives signal from the robot,mallet goes to the respective coordinate,mallet hits the bar,goes to the next coordinate and repeats|
|4.|Multiple tunes|Tunes play according to the movement of the mallet,waits for the next signal|
  


![change3](https://user-images.githubusercontent.com/47131020/52989914-9932eb80-342b-11e9-812b-ccbfddc205ef.PNG)




# Write the glass box representation of the system in terms of functional blocks:



![change1](https://user-images.githubusercontent.com/47131169/52989987-ffb80980-342b-11e9-84b8-18c25594b508.PNG)





# Complete the morphological chart by exploring the other alternative means of achieving the functions:


|sl.no|Sub Function|Mean 1|Mean 2|Mean 3|Mean 4|
|-----|------------|------|------|------|------|
|1.|Selecting the saved tune|keyboard|mobile(Bluetooth)|remote|PC/Laptop|
|2.|Response of the touch|LED connected to that particular bar glows|all the LED bulb glows when music is played|random arrangement of LED||
|3.|Detection of touch|Capacitive touch sensors|Resistive touch sensors|IR sensors||
|4.|Movement|one mallet plays the whole music|one mallet on each bar|slider mallet|solenoids(to hit the bar)|


     