# Product Architecture

## Objective observed
1. User friendly
2. Affordable
3. Sensing Property
4. Accuracy
5. Efficiency
6. Portable

## Weights assigned to prioritized

Sr. No|Objective|Weights
-|-|-|
1.|User friendly|9
2.|affordable|7
3.|Sensing ability|5
4.|accuracy|4
5.|Efficiency|6
6.|Portable|2

## PUGH Chart
Objectives|Weightage|Design 1|Design 2|Design 3|Design 4
-|-|-|-|-|-
User friendly|9|+|+|++|Datum
Affordable|7|+|0|-|Datum
Sensing ability|5|0|-|-|Datum
Accuracy|4|-|+|++|Datum
Efficiency|6|+|+|+|Datum
Portable|2|+|0|+|
+Score||24|19|34|0
-Score||4|5|12|0
Total||20|14|22|0

## Justification

### Design 1

Objective|score given|Justification
|-|-|-|
User friendly|+9|It can be handled more easily as compare to 4th design. 
affordable|+7|Using cheaper parts we can make a better machine with almost similar price
Sensing ability|0|since we are using only IR sensor for both machines sensing property remains same for all.
accuracy|-4|The fall of rangoli is thicker so accuracy is reduced.
Efficiency|+6|This machine is efficient enough than 4th design.
Portable|+2|Machine can be moved anywhere without damaging it.

### Design 2

Objective|score given|Justification
|-|-|-|
User friendly|+9|As similar to first design only it can be handles easily without harming anyone.
affordable|0|Production of this machine costs almost same as 4th machine costs.
Sensing ability|-5|This machine has IR sensor on upper part due to which Rangoli Funnel may damage IR sensing causing sensing deficiency.
accuracy|+4|The rangoli will remain constant and thin which will make it accurate.
Efficiency|+6|This machine has better efficiency than 4th machine.
Portable|0|Both the machine are comparatively equal in portability. 

### Design 3

Objective|score given|Justification
|-|-|-|
User friendly|+18|The most useful machine handles so easily that it can be operates only on just few commands.
affordable|-7|Since it is most useful,the parts being used for making are of good quality with durability which costs more compare to other material
Sensing ability|-5|position of IR sensor placed may give damage to sensor due to movement of container.
accuracy|+8|The falling of rangoli is maintained continuously and thickness is also better than other machines.
Efficiency|+6|This machine is efficient enough than 4th design.
Portable|0|Both the machine are comparatively equal in portability. 

### Design 4

Objective|score given|Justification
|-|-|-|
User friendly|0|Datum
affordable|0|Datum
Sensing ability|0|Datum
accuracy|0|Datum
Efficiency|0|Datum
Portable|0|Datum

# Selected Design

![design 3](https://user-images.githubusercontent.com/46932508/52909279-53034e00-32ac-11e9-8d8e-89fad93dcd33.JPG)

## Clustering of glass box

![r3 - clustering of glass box 4](https://user-images.githubusercontent.com/46948118/53069602-90611900-3502-11e9-9c8f-2aa49d59ab5c.PNG)


## Sub systems Identified
1. Control Unit
2. Storage and Disposal Unit
3. Movement Unit

## Justification
Subsystem 1 - Control Unit
-
Interactions|Storage and Disposal Unit|Movement Unit
-|-|-
Energy interaction|1|1
Data interaction|1|1
Material interaction|0|0
Spatial interaction|0|0

**Explanation:**
 The control system consists of the input unit  such as electrical energy and codes. For storage and disposal unit and Movement unit energy is required due to which there is energy interaction between these two subsystems with control unit. The codes stored in control unit are used for movement of container and for disposal of Rangoli so there is data interaction between Control unit and Other two subsystems. There is no any kind of material and spatial interaction between control unit and other two units because control unit consists of only invisible data.

Subsystem 2 - Storage and Disposal Unit
-
Interactions|Control Unit|Movement Unit
-|-|-
Energy interaction|1|0
Data interaction|1|0
Material interaction|0|1|
Spatial interaction|0|1

**Explanation:**
 For storage and disposal the energy and codes is required which are taken from control unit therefor there is energy and data interaction between these subsystems.then passing of rangoli is there by storage unit to movement unit and movement of container is also there ,Therefor Material and spatial interaction happens between storage and movement unit. There is no any kind of material and spatial interaction between control unit and storage unit.

Subsystem 3 - Movement Unit
-
Interactions|Control Unit|Storage and Disposal Unit
-|-|-
Energy interaction|1|0
Data interaction|1|0
Material interaction|0|1
Spatial interaction|0|1

**Explanation:**
For storage and disposal the energy and codes is required which are taken from control unit therefor there is energy and data interaction between these subsystems.then passing of rangoli is there by storage unit to movement unit and movement of container is also there ,Therefor Material and spatial interaction happens between storage and movement unit. There is no any kind of material and spatial interaction between control unit and storage unit.

 
 
# Functional tree Vs Component hierarchy
Sr.NO.|Function|Components
-|-|-
1.|Energy input|battery
2.|Storage unit|Funnel
3.|Signal|wireless device
4.|Rangoli dropping|Servo motor
5.|Mechanism|Belt mechanism
6.|Indication|light
7.|Termination Indication|LED bulb
