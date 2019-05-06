# Building Phase

## Sub System Name: 
Control unit

## Fabrication Plan
Part name|Off the shelf or Hand-made|Type of material|Fabrication process if needed|
|-|-|-|-|
LED Bulbs|Off the shelf|-|-|
Resistors|Off the shelf|-|-|

## Interaction aspect details
Interactions|Storage and Disposal Unit|Movement Unit
-|-|-
Energy interaction|1|1
Data interaction|1|1
Material interaction|0|0
Spatial interaction|0|0

## Code
#include<Servo.h>
Servo myservo;
int pos=0;


int in1=8;

int in2=9;

int in3=12;

int in4=10;

int ine1=7;

int ine2=13;

void setup() {

  Serial.begin(9600);

myservo.attach(5);

pinMode(in1,OUTPUT);

pinMode(in2,OUTPUT);

pinMode(in3,OUTPUT);

pinMode(in4,OUTPUT);

pinMode(ine1,OUTPUT);


pinMode(ine2,OUTPUT);


}


void loop() {

  char ch=Serial.read();

  myservo.write(pos);

   
  

if(ch=='1')

 {

   for(pos=0;pos<=30;pos +=1)

  {

    myservo.write(pos);

    delay(50);

  }

   //2

  digitalWrite(in3,HIGH);

  digitalWrite(in4,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay((1.5/2)*1000);

   digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

  //1

  digitalWrite(in1,HIGH);

  digitalWrite(in2,LOW);


  analogWrite(ine1,200);

  digitalWrite(in3,HIGH);

  digitalWrite(in4,HIGH);

  delay(2.51*925); 

   digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

  //2

  digitalWrite(in3,HIGH);

  digitalWrite(in4,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay((1.75/2)*1000); 

  digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

  

   for(pos=30;pos>=0;pos -=1)

  {

    myservo.write(pos);

    delay(5);

  }



   //4

  digitalWrite(in4,HIGH);

  digitalWrite(in3,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay(2*830);

   digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

   for(pos=0;pos<=30;pos +=1)

  {

    myservo.write(pos);

    delay(50);

  }

  //3

  digitalWrite(in1,LOW);

  digitalWrite(in2,HIGH);

  analogWrite(ine1,200);

  digitalWrite(in3,HIGH);

  digitalWrite(in4,HIGH);

  delay(1.25*925);

   digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

  //2

  digitalWrite(in3,HIGH);

  digitalWrite(in4,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay(1.5*1000);

   digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

  //3

  digitalWrite(in1,LOW);

  digitalWrite(in2,HIGH);

  analogWrite(ine1,200);

  digitalWrite(in3,HIGH);

  digitalWrite(in4,HIGH);

  delay(1.25*925);

   digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

   for(pos=30;pos>=0;pos -=1)

  {

    myservo.write(pos);

    delay(5);

  }

   //4

  digitalWrite(in4,HIGH);

  digitalWrite(in3,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay(1.5*925);

   digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

  

}

else if(ch=='2')

{

  

  for(pos=0;pos<=30;pos +=1)

  {

    myservo.write(pos);

    delay(50);

  }

  //1

  digitalWrite(in1,HIGH);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,HIGH);

  digitalWrite(in4,HIGH);

  delay(2*925);

  //2

  digitalWrite(in3,HIGH);

  digitalWrite(in4,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay(1.5*1000);

  //3

  digitalWrite(in1,LOW);

  digitalWrite(in2,HIGH);

  analogWrite(ine1,200);

  digitalWrite(in3,HIGH);

  digitalWrite(in4,HIGH);

  delay(2*925);

  //4

  digitalWrite(in4,HIGH);

  digitalWrite(in3,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay(1.5*830);

  

  digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

  {

  for(pos=30;pos>=0;pos -=1)

  {

    myservo.write(pos);

    delay(5);

}

}

}

 else if(ch=='3')

 {



 for(pos=0;pos<=30;pos +=1)

 {

    myservo.write(pos);

    delay(5);

  }

}



 

 else if(ch=='4')

{



  for(pos=30;pos>=0;pos -=1)

  {

    myservo.write(pos);

    delay(5);

  }



}

if (ch=='5')

 {

   

  for(pos=0;pos<=30;pos +=1)

  {

    myservo.write(pos);

    delay(5);

  }

  //4

  digitalWrite(in4,HIGH);

  digitalWrite(in3,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay(1.5*830);

 

  //1

  digitalWrite(in1,HIGH);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,HIGH);

  digitalWrite(in4,HIGH);

  delay(2*0.35*925);

   //2

  digitalWrite(in3,HIGH);

  digitalWrite(in4,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay(0.35*1.5*1000);

  //1

  digitalWrite(in1,HIGH);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,HIGH);

  digitalWrite(in4,HIGH);

  delay(2*0.35*925);

  //4

  digitalWrite(in4,HIGH);

  digitalWrite(in3,LOW);

  analogWrite(ine2,170);

  digitalWrite(in1,HIGH);

  digitalWrite(in2,HIGH);

  delay(1.5*830);

 

 

 

  digitalWrite(in1,LOW);

  digitalWrite(in2,LOW);

  analogWrite(ine1,200);

  digitalWrite(in3,LOW);

  digitalWrite(in4,LOW);

   for(pos=30;pos>=0;pos -=1)

  {

    myservo.write(pos);

    delay(5);

}

  

 }


}

## Testing Phase
Planned inputs for the function|Test procedure for checking function|Expected output for the function|Actual output after testing|Pass/Fail
|-|-|-|-|-|
code for movement and dropping of rangoli|running the code|proper functioning of previous sub-systems|functioning sub-systems |pass|