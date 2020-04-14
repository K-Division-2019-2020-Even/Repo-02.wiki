# 1) SUBSYSTEM NAME :
Sprinkler and Mop
## 2) FABRICATION PLAN :
Sprinkler involves 1 dc motor and Mop involves 2 dc motor 
### PROGRAM 
 
void setup() {
  
// put your setup code here, to run once:

pinMode(6,OUTPUT);

pinMode(5,OUTPUT);

pinMode(4,OUTPUT);

pinMode(3,OUTPUT);

pinMode(2,OUTPUT);

pinMode(1,OUTPUT);

}


void loop() {

  // put your main code here, to run repeatedly:

char a=Serial.read();

 if(a=='M')//if user gives input as M than Mops starts moving that is one mop in clockwise and 
other in anticlockwise direction

 {

  Serial.println(a);

  digitalWrite(6,HIGH);

  digitalWrite(5,LOW);

  digitalWrite(4,LOW);

  digitalWrite(3,HIGH);

 }

 else if(a=='W')//if user gives input as W than sprinkler starts sprinkling

 {

  Serial.println(a);

  digitalWrite(2,HIGH);

  digitalWrite(1,LOW);

  digitalWrite(2,LOW);

  digitalWrite(1,HIGH);

 }


}
### INTEGRATED CODE FOR SPRINT 1 AND SPRINT 2:
  
void setup() 

{
  
// put your setup code here, to run once:

pinMode(13,OUTPUT);

pinMode(12,OUTPUT);

pinMode(8,OUTPUT);

pinMode(7,OUTPUT);

pinMode(6,OUTPUT);

pinMode(5,OUTPUT);

pinMode(4,OUTPUT);

pinMode(3,OUTPUT);

pinMode(2,OUTPUT);

pinMode(1,OUTPUT);

pinMode(14,INPUT);

Serial.begin(9600);

}

void loop() 

{
  
// put your main code here, to run repeatedly:
  
char a=Serial.read();
  
char b=digitalRead(14);
  
Serial.println(b);
  
if(b==1)
  
{
  
if(a=='L')//if user gives input as L the bot will move in left direction
  
{  
  
Serial.println(a);
  
digitalWrite(13,LOW);
  
digitalWrite(12,LOW);
  
digitalWrite(8,HIGH);
  
digitalWrite(7,LOW);
  
}
 
else if(a=='R')//if user gives input as R the bot will move in right direction
 
{
  
Serial.println(a);
  
digitalWrite(13,HIGH);
  
digitalWrite(12,LOW);
  
digitalWrite(8,LOW);
  
digitalWrite(7,LOW);

}

}

else if(b==0)

{
 
if(a=='Z')//if user gives input as Z the bot will stop moveing  

{
  
Serial.println(a);
  
digitalWrite(13,LOW);
  
digitalWrite(12,LOW);
  
digitalWrite(8,LOW);
  
digitalWrite(7,LOW);

}

else if(a=='S')//if user gives input as S the bot will start
 
{
  
Serial.println(a);
  
digitalWrite(13,HIGH);
  
digitalWrite(12,LOW);
  
digitalWrite(8,HIGH);
  
digitalWrite(7,LOW);
 
}
 
else if(a=='M')//if user gives input as M than Mops starts moving that is one mop in clockwise and other in anticlockwise direction
 
{
  
Serial.println(a);
  
digitalWrite(6,HIGH);
  
digitalWrite(5,LOW);
  
digitalWrite(4,LOW);
  
digitalWrite(3,HIGH);
 
}
 
else if(a=='W')//if user gives input as W than sprinkler starts sprinkling
 
{
  
Serial.println(a);
  
digitalWrite(2,HIGH);
  
digitalWrite(1,LOW);
  
digitalWrite(2,LOW);
  
digitalWrite(1,HIGH);
 
}

}
 
}