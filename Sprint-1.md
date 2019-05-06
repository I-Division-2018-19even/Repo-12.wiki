# Building Phase

## Sub System Name: 
Movement Unit

## Fabrication Plan
Part name|Off the shelf or Hand-made|Type of material|Fabrication process if needed|
|-|-|-|-|
Stationary Base|Hand-made|Acrylic sheet|Laser Cutting|
Movable base|Hand-made|Acrylic sheet|Laser Cutting|
DC motors|Off the shelf|-|-|
L289 motor driver|Off the shelf|-|-|
Connecting wires|Off the shelf|-|-|
c channel|Off the shelf|Aluminium|-|
Nylon rod|Off the shelf|Nylon|-|
Metal pipe|Off the shelf|Aluminium|-|
Pulleys|Off the shelf|Wood|-|
Support for base|off the shelf|Aluminium|-|
L-clamps|off the shelf|Aluminium|-|
Nuts|Off the shelf|Aluminium|-|
Bolts|Off the shelf|Aluminium|-|

## Interaction aspect details
Interactions|Control Unit|Storage and Disposal Unit
-|-|-
Energy interaction|1|0
Data interaction|1|0
Material interaction|0|1
Spatial interaction|0|1

## Physical Implementation

![sprint 1](https://user-images.githubusercontent.com/46932508/57215879-dca0fd00-700b-11e9-8a09-ef92c169e51d.jpg)

## Code 

int pos=0;

int in1=8;

int in2=9;

int in3=10;

int in4=12;

int ine1=7;

int ine2=13;

void setup() {

  Serial.begin(9600);

pinMode(in1,OUTPUT);

pinMode(in2,OUTPUT);

pinMode(in3,OUTPUT);

pinMode(in4,OUTPUT);

pinMode(ine1,OUTPUT);

pinMode(ine2,OUTPUT);


}


void loop()

 {

  char ch=Serial.read();
   
  


if

(ch=='1')
 { 



 //1
 
 digitalWrite(in1,HIGH);
 
 digitalWrite(in2,LOW);
 
 analogWrite(ine1,200);
 
 digitalWrite(in3,HIGH);
 
 digitalWrite(in4,HIGH);
 
 delay(1000);
 
 //2
 
 digitalWrite(in3,HIGH);
 
 digitalWrite(in4,LOW);
 
 analogWrite(ine2,170);
 
 digitalWrite(in1,HIGH);
 
 digitalWrite(in2,HIGH);
 
 delay(1000);
 
 //3
 
 digitalWrite(in1,LOW);
 
 digitalWrite(in2,HIGH);
 
 analogWrite(ine1,200);
 
 digitalWrite(in3,HIGH);
 
 digitalWrite(in4,HIGH);
 
 delay(1000);
 
 //4
 
 digitalWrite(in4,HIGH);
 
 digitalWrite(in3,LOW);
 
 analogWrite(ine2,170);
 
 digitalWrite(in1,HIGH);
 
 digitalWrite(in2,HIGH);
 
 delay(100);
 
 
 
 digitalWrite(in1,LOW);
 
 digitalWrite(in2,LOW);
 
 analogWrite(ine1,200);
 
 digitalWrite(in3,LOW);
 
 digitalWrite(in4,LOW);
  
 }

}
  

## Testing Phase 
Planned inputs for the function|Test procedure for checking function|Expected output for the function|Actual output after testing|Pass/Fail
|-|-|-|-|-|
code |running the code|movement in x-axis|movement in x-axis|movement in x-axis|pass
code |running the code|movement in y-axis|movement in y-axis|movement in x-axis|pass
