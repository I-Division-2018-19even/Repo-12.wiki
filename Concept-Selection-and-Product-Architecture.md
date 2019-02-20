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

![](https://user-images.githubusercontent.com/46948118/53064291-47eb3080-34ed-11e9-97ee-3e3709381f24.PNG)

## Sub system Identfied
1. Input And Memory Unit
2. Indication Unit
3. Storage and disposal unit
4. Sensing Module

## Justification
Subsystem 1 - Input and memory unit
-
Interactions|Indication Unit|Storage and disposal unit|Sensing Module
-|-|-|-
Energy interaction|1|1|1
Data interaction|1|1|1
Material interaction|0|0|0
Spatial interaction|0|0|0

**Explanation:**
 In the indication of light some amount of electrical energy is required,for storage and passing of Rangoli the system uses the input energy and for sensing property the stored code is required due to these all things there is Energy interaction between subsystem 1 and subsystem 2,3 and 4.
 The data is stored in arduino mega which comes under memory unit. From this subsystem data is transferred to all other subsystems for various purpose like indication,disposal and sensing properties. This is how subsystem 1 is linked with other subsystems using Data interaction.
 There is no any kind of spatial interaction between subsystem 1 and other subsystems.
 There is no any kind of material interaction between subsystem 1 and other subsystems because subsystem 1 contains only memory storage due to which no material interaction occurs.
  
Subsystem 2 - Indication Unit
-
Interactions|Input and memory unit|Storage and disposal unit|Sensing Module
-|-|-|-
Energy interaction|0|0|0
Data interaction|0|0|0
Material interaction|0|0|0
Spatial interaction|0|0|0

**Explanation:**
 Since indication unit is the terminator unit of system there is no any energy,data,material or spatial interaction of this subsystem with other subsystems.

Subsystem 3 - Storage and disposal unit
-
Interactions|Input and memory unit|Indication Unit|Sensing Module
-|-|-|-
Energy interaction|0|0|0
Data interaction|0|1|0
Material interaction|0|0|0
Spatial interaction|0|0|0

**Explanation:**
 Here for stored rangoli and indication data is transferred from indication unit to disposal unit. otherwise this subsystem 3 is not interact with any other subsystem.

Subsystem 4 - Sensing Module
-
Interactions|Input and memory unit|Indication Unit|Storage and disposal unit
-|-|-|-
Energy interaction|0|1|0
Data interaction|1|0|1
Material interaction|0|0|0
Spatial interaction|0|0|0

**Explanation:**
 In subsystem 4 the energy is only transferred for indication purpose which shows energy interaction between subsystem 4 and 2. But with subsystem 1 and 3 there in no any kind of energy interaction. When any obstacle is sensed subsystem 4 sends signal to subsystem to stop motion and sends signal to subsystem 2 to indicate the issue therefore there is a flow of data from subsystem 4 to subsystems 1 and 3
 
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
