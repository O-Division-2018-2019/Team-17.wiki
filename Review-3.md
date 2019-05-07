# Phase 2:conceptual design

Below are the identified and prioritized objectives
1.  Easy to use
2. Entertaining
3. Type of music
4. Light weight
5. Portable 

|sl no.|Objectives|Weightage|
|------|----------|---------|
|1.|Easy to use|8|
|2.|entertaining|7|
|3.|Type of music|6|
|4.|Light weight|5|
|5.|Portable|4| 

## PUGH Chart 

|Objective|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|---------|---------|-------------|-------------|-------------|-------------|
|Easy to use|8|0|0|DATUM|0|
|Entertaining|7|++|+|DATUM|+|
|Type of music(tempo)|6|+|0|DATUM|+|
|Light weight|5|-|--|DATUM|-|
|Portable|4|0|0|DATUM|0|
|+Score|-|20|7|0|13|
|-Score|-|5|10|0|5|
|Total|-|15|-3|0|8|

The best concept selected is Design 1


![img_0259](https://user-images.githubusercontent.com/47131020/53144494-80a90980-35c2-11e9-82ea-b65dba9672f0.JPG)




![img_0260](https://user-images.githubusercontent.com/47131020/53144626-0cbb3100-35c3-11e9-9910-16e727db6b40.JPG)






## Justifications:

|Design idea no.|objective|score given|justification|
|---------------|---------|-----------|-------------|
| |Easy to use|0|Since both datum and design 1 are based on program| 
| |Entertaining|7|It can be operated without mallets|
|1|Type of music(tempo)|0|It can play faster tunes|
| |Light weight|0|Aluminium bars are used which makes it heavy|
| |Portable|-4|None of the models are portable|
| |        |  |                               | 
| |Easy to use|0|Since both datum and design 1 are based on program| 
| |Entertaining|-7|It is attractive and uses interesting mechanisms|
|2|Type of music(tempo)|0|Has similar tempo compared to datum|
| |Light weight|0|Aluminium bars are used which makes it heavy|
| |Portable|-4|None of the models are portable| 
| |        |  |                               |
| |Easy to use|9|Since both datum and design 1 are based on program| 
| |Entertaining|-14|It can play faster tunes|
|4|Type of music(tempo)|0|Has similar tempo compared to datum|
| |Light weight|0|It has many bars and mallets|
| |Portable|-4|None of the models are portable| 

# Glass Box Representation:


![Capture 35](https://user-images.githubusercontent.com/47131169/57313181-aa2af900-710c-11e9-9973-ccc189f62c9d.PNG)


## Identified subsystem list:
|SI.No|Subsystem Name|
|-----|--------------|
|1.|Controls|
|2.|Movements|
|3.|Notifications|
|4.|Output|

### Subsystem 1
|   |subsystem2|subsystem3|subsystem4|
|---|----------|----------|----------|
|Energy interaction|yes|yes|yes|
|Data interaction|yes|No|No|
|Material interaction|No|No|No|
|Spatial interaction|No|No|No|

**Explanation:** There will be the interaction of data between Controls and movement as the motion of mallet will depend on the signals given by the controlling unit. 

### Subsystem 2
|   |subsystem1|subsystem3|subsystem4|
|---|----------|----------|----------|
|Energy interaction|yes|yes|yes|
|Data interaction|Yes|Yes|No|
|Material interaction|No|No|No|
|Spatial interaction|No|Yes|No|

**Explanation:** The movement of mallet will depend on the signals given by controlling unit and also there will be data interaction between movement and notification as which LED that has to be lit should be notified after the mallet hits the bar. There will be spatial(physical) interaction between movement and notification as the bar need to be hit by the mallet

### Subsystem 3
|   |subsystem1|subsystem2|subsystem4|
|---|----------|----------|----------|
|Energy interaction|yes|yes|yes|
|Data interaction|No|Yes|No|
|Material interaction|No|No|No|
|Spatial interaction|No|Yes|No|

**Explanation:** There will be data interaction between notification and movement as which LED has to be lit should be notified after the mallet hits the bar . There will be spatial(physical) interaction between notification and movement as the bar need to be hit by the mallet.

### Subsystem 4
|   |subsystem1|subsystem2|subsystem3|
|---|----------|----------|----------|
|Energy interaction|yes|yes|yes|
|Data interaction|No|No|No|
|Material interaction|No|No|No|
|Spatial interaction|No|No|No|

**Explanation:** There will be energy interaction between all the sub-systems as all the sub-systems will work on the same energy source.


