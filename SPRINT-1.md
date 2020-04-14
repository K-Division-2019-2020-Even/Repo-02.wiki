### 1) SUBSYSTEM NAME :
Movement and casing .
### 2) FABRICATION PLAN :
### 3) CODE:

void setup() 
{
  
// put your setup code here, to run once:

pinMode(13,OUTPUT);

pinMode(12,OUTPUT);

pinMode(8,OUTPUT);

pinMode(7,OUTPUT);

pinMode(14,INPUT);

Serial.begin(9600);

}

void loop() {
  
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

 
 }