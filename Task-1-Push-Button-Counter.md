# TASK 1: Push Button Counter

## Objective
To design a simple push button counter using a microcontroller.

## Components Required
- Arduino Uno
- Push Button
- 10kΩ Resistor
- Breadboard
- Jumper Wires
- LED (optional)

## Working Principle
Each time the push button is pressed, the counter value increases by one and is displayed on the serial monitor.

## Circuit Description
- Push button connected to digital pin 2
- One end of button to 5V
- Other end to ground through resistor
- Arduino powered via USB

## Arduino Code
```cpp
int buttonPin = 2;
int count = 0;
int lastState = LOW;

void setup() {
  pinMode(buttonPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  int currentState = digitalRead(buttonPin);

  if (currentState == HIGH && lastState == LOW) {
    count++;
    Serial.print("Count: ");
    Serial.println(count);
    delay(300);
  }
  lastState = currentState;
}
