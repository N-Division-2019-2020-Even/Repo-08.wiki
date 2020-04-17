#include<LiquidCrystal.h>;

LiquidCrystal lcd(8, 9, 10, 11, 12, 13);


int analogpin=A0;

int ledpinr=2;

int ledping=4;

int ledpinb=6;

int inputValue=0;

int outputValue=0;

void  setup() 

{

  lcd.begin(16, 2);

  Serial.begin(9600);

  pinMode(2,OUTPUT);

  pinMode(4,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(A8,INPUT);

  lcd.print("TEMPERATURE:");
  
}

void loop() 

{


inputValue=analogRead(analogpin);

  Serial.print("Input: ");

  Serial.println(inputValue);

  outputValue=map(inputValue,0,1023,0,255);

  Serial.print("Output: ");

  Serial.println(outputValue);

  analogWrite(ledpinr,outputValue);

delay(1000);

 analogWrite(ledpinr,outputValue);

delay(1000);

 analogWrite(ledping,outputValue);

 delay(1000);

 analogWrite(ledping,outputValue);

 delay(1000);

  analogWrite(ledpinb,outputValue);

  delay(1000);

   analogWrite(ledpinb,outputValue);

  delay(1000);

  while(1)

{

float t; 

t=(500*analogRead(A8))/1023;

lcd.setCursor(0,1);

lcd.print(t);

lcd.setCursor(0,2);

Serial.print(t);

delay(1000);

}
  
}