
## Circuit Diagram

![image](https://user-images.githubusercontent.com/105410153/186101215-515b6fa8-be89-4800-b905-3007233ea499.png)

## Code used:

#include<Servo.h>

Servo tap_servo1;
Servo tap_servo2;


int sensor_pin1=5;
int tap_servo_pin1=8;

int sensor_pin2=6;
int tap_servo_pin2=7;



int val;
int val2;

void setup() 
{
  // put your setup code here, to run once:
pinMode(sensor_pin1,INPUT);
tap_servo1.attach(tap_servo_pin1);

pinMode(sensor_pin2,INPUT);
tap_servo2.attach(tap_servo_pin2);


}

void loop() {
  // put your main code here, to run repeatedly:
val=digitalRead(sensor_pin1);

if(val==0)
{
  //tap_servo1.write(0);

//delay(100);
//tap_servo1.writeMicroseconds(1000);
  //delay(500);
  tap_servo1.writeMicroseconds(1500);
  delay(800);
  tap_servo1.writeMicroseconds(3500);
  delay(500);
  tap_servo1.writeMicroseconds(1500);
  delay(800);
  tap_servo1.writeMicroseconds(3500);
  delay(500);
  tap_servo1.writeMicroseconds(1000);
  delay(500);
  tap_servo1.writeMicroseconds(1000);
  delay(500);
 
}
if(val==1)
{//tap_servo1.detach();
  tap_servo1.write(90);



}

val2=digitalRead(sensor_pin2);

if(val2==0)
{
  tap_servo2.write(0);

  //tap_servo1.write(0);

//delay(100);
//tap_servo1.writeMicroseconds(1000);
  //delay(500);
  tap_servo2.writeMicroseconds(1500);
  delay(800);
  tap_servo2.writeMicroseconds(3500);
  delay(500);
  tap_servo2.writeMicroseconds(1500);
  delay(800);
  tap_servo2.writeMicroseconds(3500);
  delay(500);
  tap_servo2.writeMicroseconds(1000);
  delay(500);
  tap_servo2.writeMicroseconds(1000);
  delay(500);

  
}
if(val2==1)
{tap_servo2.write(90);

}

}


## Working Images
![p1](https://user-images.githubusercontent.com/105410153/186100694-6d78dfe1-d148-41c8-bfe5-7f69f52f1aba.jpeg)

![p2](https://user-images.githubusercontent.com/105410153/186100984-d3b4426c-c7a6-435b-86fe-c47ebac398e2.jpeg)
