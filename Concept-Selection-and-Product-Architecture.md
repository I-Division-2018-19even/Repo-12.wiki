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
Affordable|7|0|0|-|Datum
Sensing ability|5|+|-|-|Datum
Accuracy|4|-|+|++|Datum
Efficiency|6|+|+|+|Datum
Portable|2|+|0|+|
+Score||22|19|34|0
-Score||4|5|12|0
Total||18|14|22|0

## Justification

### Design 1

Objective|score given|Justification
|-|-|-|
User friendly|+9|
affordable|0|
Sensing ability|+5|
accuracy|-4|
Efficiency|+6|
Portable|+2|

### Design 2

Objective|score given|Justification
|-|-|-|
User friendly|+9|
affordable|0|
Sensing ability|-5|
accuracy|+4|
Efficiency|+6|
Portable|0|

### Design 3

Objective|score given|Justification
|-|-|-|
User friendly|+18|
affordable|-7|
Sensing ability|-5|
accuracy|+8|
Efficiency|+6|
Portable|0|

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

![](https://user-images.githubusercontent.com/46948118/52928097-13983880-3364-11e9-8ac6-ccba59186ddd.PNG)

## Sub system Identfied
1. Input And Memory Unit
2. Indication Unit
3. Storage and Disposal unit
4. Sensing Module

## Justification
Subsystem 1
-
Interactions|Sub System 2|Sub System 3|Sub System 4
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
  
Subsystem 2
-
Interactions|Sub System 1|Sub System 3|Sub System 4
-|-|-|-
Energy interaction|0|0|0
Data interaction|0|0|0
Material interaction|0|0|0
Spatial interaction|0|0|0

**Explanation:**
 Since indication unit is the terminator unit of system there is no any energy,data,material or spatial interaction of this subsystem with other subsystems.

Subsystem 3
-
Interactions|Sub System 1|Sub System 2|Sub System 4
-|-|-|-
Energy interaction|0|0|0
Data interaction|0|1|0
Material interaction|0|0|0
Spatial interaction|0|0|0

**Explanation:**
 Here for stored rangoli and indication data is transferred from indication unit to disposal unit. otherwise this subsystem 3 is not interact with any other subsystem.

Subsystem 4
-
Interactions|Sub System 1|Sub System 2|Sub System 3
-|-|-|-
Energy interaction|0|1|0
Data interaction|1|0|1
Material interaction|0|0|0
Spatial interaction|0|0|0

**Explanation:**
 In subsystem 4 the energy is only transferred for indication purpose which shows energy interaction between subsystem 4 and 2. But with subsystem 1 and 3 there in no any kind of energy interaction. When any obstacle is sensed subsystem 4 sends signal to subsystem to stop motion and sends signal to subsystem 2 to indicate the issue therefore there is a flow of data from subsystem 4 to subsystems 1 and 3
 