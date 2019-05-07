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
|1.|Controlling remotely  |Turning the robot ON/OFF,manually operating each slug and selecting the saved tune|
|2.|Playing the music|Receives signal from the robot,slug goes to the respective coordinate,slug hits the rod,goes to the next coordinate and repeats|
|3.|Multiple tunes|Tunes play according to the movement of the slug,waits for the next signal|
  


![Capture 35](https://user-images.githubusercontent.com/47131169/57313181-aa2af900-710c-11e9-9973-ccc189f62c9d.PNG)





# Write the glass box representation of the system in terms of functional blocks:



![Capture37](https://user-images.githubusercontent.com/47131169/57313107-8667b300-710c-11e9-981a-3437f7a4df69.PNG)



# Complete the morphological chart by exploring the other alternative means of achieving the functions:


|sl.no|Sub Function|Mean 1|Mean 2|Mean 3|Mean 4|
|-----|------------|------|------|------|------|
|1.|Selecting the saved tune|keyboard|mobile(Bluetooth)|remote|PC/Laptop|
|2.|Detection of touch|Capacitive touch sensors|Resistive touch sensors|IR sensors||
|3.|Movement|one mallet plays the whole music|one mallet on each bar|slider mallet|solenoids(to hit the bar)|


     