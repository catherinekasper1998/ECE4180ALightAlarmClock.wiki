## Requirements

a parts list, schematic, source code, photos, and videos. The web page should explain the project idea, provide instructions, code, and hardware setups so that anyone could recreate your project along with photos and videos along with all team member names. Documentation is a bit more critical this term since I can’t see your project this term!

## Parts List
* Mbed
* LED matrix/light ring
* Power Supply (likely 5V)
* Bluetooth (possibly wifi)
* LCD
* Speaker
* 7 Pushbuttons (2 for snooze and stop, 5 for user interface)
* breadboard
* 3D-printed box

<img src="https://user-images.githubusercontent.com/82473050/116794801-e85e1780-aa9d-11eb-9fc4-f1bb8f0be699.png" width="450">


_Hardware Connections Diagram_

## Pin Layout

| MBED  | Adafruit Bluefruit LE |
| ------------- | ------------- |
| no connection | RTS |
| gnd | CTS |
| p27 | TXO |
| p28 | RXI |
| gnd | gnd |
| Vu | Vin |

| MBED  | uLCD_4DGL |
| ------------- | ------------- |
| p9 | tx |
| p10 | rx |
| p11 | reset |
| gnd | gnd |
| Vu | 5V |

| MBED  | TI TPA2005D1 Class D Audio Amp | Speaker |
| ------------- | ------------- | ------------- |
| p21 | in + |  |
| | out + | + |
| | out - | - |
| gnd | pwr - | |
| Vout | pwr + | |

| MBED  | Push Button |
| ------------- | ------------- |
| p8 | snoozePB |
| p15 | sleepPB |
| p16 | upPB |
| p17 | downPB |
| p18 | leftPB |
| p19 | rightPB |
| p20 | centerPB |

| MBED  | RGB LED Ring |
| ------------- | ------------- |
| p13 | Data In |
| - | Data Out |
| 5V (outside power) | Power |
| GND | GND |

| MBED  | RGB LED 32x16 Matrix |
| ------------- | ------------- |
| p5 | G1 (Green Upper Half) |
| p6 | R1 (Red Upper Half) |
| p7 | B1 (Blue Upper Half) |
| p8 | G2 (Green Lower Half) |
| p9 | R2 (Red Lower Half) |
| p10 | B2 (Blue Lower Half) |
| p24 | A (Row Address) |
| p25 | B (Row Address) |
| p26 | C (Row Address) |
| GND | D (only 32x32 matrix)|
| p22 | LAT (Data Latch) |
| p11 | CLK (Data Clock) |
| p23 | OE (Output Enable) |
| GND | GND |
| GND | GND |
| GND | GND |






## Images of Hardware Set Up


<img src="https://user-images.githubusercontent.com/44876776/116821890-e18cde80-ab49-11eb-860e-88894947f020.jpeg" width="450">

_Full System Connections Image (Outside of the Box)_

<img src="https://user-images.githubusercontent.com/44876776/116821924-16009a80-ab4a-11eb-99e7-e859d0d6aa28.jpeg" width="450">

_Close Up of User Interface Connections_

<img src="https://user-images.githubusercontent.com/44876776/116821893-e94c8300-ab49-11eb-8938-5b1ba7a87183.jpeg" width="450">

_Close Up of Inside the Box's Connections_

## **LED Ring**

<img src="https://user-images.githubusercontent.com/82473050/116790420-09b10a80-aa82-11eb-8cf1-07784b059354.png" width="450">

_NeoPixel Ring - 12 x 5050 RGB LED with Integrated Drivers_ 

## **LED Matrix**

<img src="https://user-images.githubusercontent.com/82473050/116791155-6e6e6400-aa86-11eb-926a-2a55bffe2282.png" width="450">

![image](https://user-images.githubusercontent.com/82473050/116791155-6e6e6400-aa86-11eb-926a-2a55bffe2282.png)


_ Medium 16x32 RGB LED matrix panel - 6mm Pitch _

![image](https://user-images.githubusercontent.com/82473050/116791019-a032fb00-aa85-11eb-8c6c-67fc41d7034d.png)

<img src="https://user-images.githubusercontent.com/82473050/116791019-a032fb00-aa85-11eb-8c6c-67fc41d7034d.png" width="450">


![image](https://user-images.githubusercontent.com/82473050/116791608-77146980-aa89-11eb-8c20-67665fd86530.png)

<img src="https://user-images.githubusercontent.com/82473050/116791608-77146980-aa89-11eb-8c20-67665fd86530.png" width="450">

## 3-D Printed Box

![image](https://user-images.githubusercontent.com/82473050/116793407-9d8bd200-aa94-11eb-8024-cb6eaa7f6d39.png)

<img src="https://user-images.githubusercontent.com/82473050/116793407-9d8bd200-aa94-11eb-8024-cb6eaa7f6d39.png" width="450">

_Walls_

![image](https://user-images.githubusercontent.com/82473050/116793660-058ee800-aa96-11eb-88b2-8a3544dced72.png)

<img src="https://user-images.githubusercontent.com/82473050/116793660-058ee800-aa96-11eb-88b2-8a3544dced72.png" width="450">

_Top_
