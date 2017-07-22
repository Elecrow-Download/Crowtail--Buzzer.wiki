The Crowtail- Button is a momentary is a momentary push button which rebounds on its own after it is released. The button outputs a HIGH  siginal when pressed, and LOW when released.

![](https://www.elecrow.com/wiki/images/thumb/7/75/Crowtail-Buzzer.JPG/400px-Crowtail-Buzzer.JPG)

Features:

Easy to use piezoelectric buzzer;
Sound Output: ≥85dB;
Resonant Frequency:2300±300Hz.

Usage:

Follow these simple steps to build a Crowtail circuit using the buzzer;

1.Hardware connection Use the Crowtail-Base Shield and connect the Crowtail-Buzzer module to the shield using a designated Crowtail Interface as shown below:

![](https://www.elecrow.com/wiki/images/thumb/d/d6/Buzzercontrol.jpg/600px-Buzzercontrol.jpg)

2.Upload the following sample sketch to make the Buzzer make a beeping noise:

#define buzzer 5 //connect Buzzer to digital pin5
void setup() {                
 // initialize the digital pin5 as an output.
 pinMode(buzzer, OUTPUT);     
}

void loop() {
 digitalWrite(buzzer, HIGH);   // set the Buzzer on
 delay(500);                  // for 500ms
 digitalWrite(buzzer, LOW);   // set the Buzzer off
 delay(500);
}