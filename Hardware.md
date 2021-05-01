## Requirements

a parts list, schematic, source code, photos, and videos. The web page should explain the project idea, provide instructions, code, and hardware setups so that anyone could recreate your project along with photos and videos along with all team member names. Documentation is a bit more critical this term since I can’t see your project this term!

## Pin Layout

| MBED  | Adafruit Bluefruit LE |
| ------------- | ------------- |
| no connection | RTS |
| gnd | CTS |
| p27 | TXO |
| p28 | RXI |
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




## Images of Hardware Set Up
