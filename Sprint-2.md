# Building Phase

## Sub System Name: 
Storage and control unit

## Fabrication Plan
Part name|Off the shelf or Hand-made|Type of material|Fabrication process if needed|
|-|-|-|-|
Servo motor|Off the shelf|-|-|
Funnel|Off the shelf|Plastic|-|
Nylon tube|Off the shelf|Nylon|-|
LED Bulbs|off the shelf|-|-|
Resistors |Off the shelf|-|-|
Extra parts for stability|Hand made|acrylic sheet|Lase cutting|
Opening/Closing |Hand made|Foam board|cut using hand-saw|
Nuts|Off the shelf|Aluminium|-|
Bolts|Off the shelf|Aluminium|-|

## Interaction aspect details
Interactions|Control Unit|Movement Unit
-|-|-
Energy interaction|1|0
Data interaction|1|0
Material interaction|0|1|
Spatial interaction|0|1

## Program

#include <Servo.h>

Servo servo1;
int pos1 = 0; 
void setup() 
{ 
  servo1.attach(8);
  Serial.begin(9600);
}


void loop() 

{

char x=Serial.read();

 if(x=='a')

{

 for (pos1 = 0; pos1 <= 90; pos1=pos1+1) { 

    servo1.write(pos1);

 }                      

}

 if(x=='b')

{

 for (pos1 = 90; pos1 >= 0; pos1=pos1-1) { 

    servo1.write(pos1); 

 }                     

}

}
 ## Testing Phase 
Planned inputs for the function|Test procedure for checking function|Expected output for the function|Actual output after testing|Pass/Fail
|-|-|-|-|-|
funnel for storage|checking for spillage by testing sub-system 1 |proper storage of rangoli without spilling|proper storage of rangoli without spilling|pass|
code for servo motor|checking for spillage by testing sub-system 1|proper dropping of rangoli|proper dropping of rangoli|pass|
code for servo|checking thickness of rangoli by testing sub-system 1|even thickness of rangoli|uneven thickness of rangoli|fail