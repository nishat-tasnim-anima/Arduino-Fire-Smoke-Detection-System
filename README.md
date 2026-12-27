# Arduino-Fire-Smoke-Detection-System
Arduino code that performs the same function. It detects smoke/gas and fire, displays the status on the LCD, and sounds the buzzer when danger is detected. This follows the same concept used in many Arduino fire alarm projects




#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

//--------------- Pin Definitions -----------------
const int flameSensor = 2;      // Digital pin from Flame Sensor
const int gasSensor   = A0;     // Analog pin from MQ-2
const int buzzer      = 8;

// MQ2 Threshold (Adjust after testing)
const int gasThreshold = 350;

void setup() {

  pinMode(flameSensor, INPUT);
  pinMode(buzzer, OUTPUT);

  digitalWrite(buzzer, LOW);

  Serial.begin(9600);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0,0);
  lcd.print(" Fire & Smoke ");
  lcd.setCursor(0,1);
  lcd.print(" Detection ");
  delay(2000);
  lcd.clear();
}

void loop() {

  int flame = digitalRead(flameSensor);
  int gasValue = analogRead(gasSensor);

  Serial.print("Gas Value: ");
  Serial.println(gasValue);

  lcd.clear();

  // Fire Detected
  if(flame == LOW)
  {
      lcd.setCursor(0,0);
      lcd.print(" FIRE ALERT!! ");

      lcd.setCursor(0,1);
      lcd.print("Flame Detected");

      tone(buzzer,1000);
      delay(500);
  }

  // Smoke/Gas Detected
  else if(gasValue > gasThreshold)
  {
      lcd.setCursor(0,0);
      lcd.print("SMOKE ALERT!!");

      lcd.setCursor(0,1);
      lcd.print("Gas:");
      lcd.print(gasValue);

      tone(buzzer,1000);
      delay(500);
  }

  // Safe Condition
  else
  {
      lcd.setCursor(0,0);
      lcd.print("System Normal");

      lcd.setCursor(0,1);
      lcd.print("Gas:");
      lcd.print(gasValue);

      noTone(buzzer);
      delay(500);
  }

}
