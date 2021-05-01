## Our Branches

Active Branches:
* main (Travor)
* settingsPageActually (Grace)
* mergeTrevorAndGraceThursday (Grace and Trevor)

Old Branches:
* TogglingOffOfSettings (Deleted)
* settingsPages (Deleted)


## Libraries To Import

TI_NEOPIXEL: https://os.mbed.com/users/tichise/code/TI_NEOPIXEL//file/d7a396a60bdc/TI_NEOPIXEL.cpp/

4DGL-uLCD-SE: https://os.mbed.com/users/4180_1/code/4DGL-uLCD-SE/docs/tip/classuLCD__4DGL.html 

RTOS: https://os.mbed.com/users/mbed_official/code/mbed-rtos/ 


## List of Functions & Threads

The following functions are associated with the led_states() function's thread.
* `void led_states()`
    * Updates the LED Ring values for the appropriate mode. Modes include: SLEEP, COLOR_WHEEL, RAINBOW, LIGHT_ON, and LIGHT_OFF.
* `void lightOn()`
    * Turns the light on at full power, full RGB produces bright white light.
* `void lightOff()`
    * Turns the led off by setting RGB to 0.
* `void lightRainbow()`
    * Using rainbow code from library to produce a rainbow effect on the LED.
* `void lightColorWheel()`
    * User selected color will be displayed. If Bluetooth is selected, a color inputted through the user's device will be shown.

The following function is associated with the playAlarmSound() function's thread.

* `void playAlarmSound()`
    * Will do a simple repeating alarm sound. Thread terminated by user inputting 'sleep'.

The following function is associated with the startSunrise() function's thread.
* `void startSunrise()`
    * For the duration of SUNRISE_AND_SUNSET_DURATION_MIN the LEDs will being as a low red for the first third, a brighter orange until two-thirds the duration, and finally a bright white until the alarm is sounded. 

The following functions are associated with the main function's thread.

* `char* getCurrentMode()`
    * Returns the current mode in the form of a char*. Modes include: SLEEP, COLOR_WHEEL, RAINBOW, LIGHT_ON, and LIGHT_OFF.
* `char* getCurrentColorWheel()`
    * Returns the current color wheel value in the form of a char*. Colors include: RED, ORANGE, YELLOW, GREEN, BLUE, PURPLE, PINK, and BT CW (BT CW = BlueTooth Color Wheel).
* `void getCurrentColorWheel()`
    * Updates the value of the Color Wheels Color Based on the user's selection. Colors include: RED, ORANGE, YELLOW, GREEN, BLUE, PURPLE, PINK, and BT CW (BT CW = BlueTooth Color Wheel).
* `void updateCursor()`
    * Updates the location of the cursor based on which page the user is on and where the cursor currently is then draws it in the new location erasing the old.
* `void viewSettingsScreen()`
    * Displays the current settings to the user when this page is accessed.
* `void changeSettingsScreen()`
    * Allows the user to change settings. Settings include: Alarm time, local time, snooze duration, sunset/sunrise duration, and the mode. 
* `void menuScreen()`
    * Displays a page that allows the user to access the view settings page or change settings page. User can also return to the home screen.
* `void homeScreen()`
    * Displays a page which contains the current alarm time, local time, current mode, and an option to go to the menu screen.
* `void updatingAlarm()`
    * Function called when user is on the change settings screen and has called to change the alarm time. Bluetooth controller or Push Buttons are used to have the user input hour, minute, and am/pm. It is then saved and set as the time for the alarm to go off.
* `void updatingLocal()`
    * Function called when user is on the change settings screen and has called to change the local time. Bluetooth controller or Push Buttons are used to have the user input hour, minute, and am/pm. It is then saved and set as the local time.
* `void updatingSnooze()`
    * Function called when user is on the change settings screen and has called to change the snooze time. Bluetooth controller or Push Buttons are used to have the user input a time in minutes for the  snooze duration to last.
* `void updatingSun()`
    * Function called when user is on the change settings screen and has called to change the sunset/sunrise time. Bluetooth controller or Push Buttons are used to have the user input a time in minutes for the sunset/sunrise duration to last.
* `void updatingMode()`
    * Function called when user is on the change settings screen and has called to change the mode. Bluetooth controller or Push Buttons are used to have the user cycle through the available modes.
* `void updatingColorWheelColor()`
    * Function called when user is on the change settings screen and has called to change the color wheel color (CW Color). Bluetooth controller or Push Buttons are used to have the user cycle through the available color values.
* `void selection()`
    * Called when user presses '1' on the Bluetooth controller. Takes action depending on the cursor selection.
* `int main()`
    * Sets initial values for the uLCD and pushbuttons. Starts the LED state thread. Begins and infinite while loop to take in user input and call proper functions, update the local time on the home page, and being the sunrise or alarm when needed.


## To do:

 - Alarm Clock Code: Trevor wrote code for the alarm clock 
 - Merge All Code
 - Alarm Sounds - Trevor has the code written for this
 - State Machine Basic Flow - grace
> * Sleep Alarm and Time stuff - trevor



## Page Layouts

> Home Page: Trevor
> * Alarm Time
> * Current Time (large in the center of the screen)
> * Current Mode
> * Menu

> Menu Page: Trevor
> * View Settings
> * Change Settings
> * Back

> View Settings: Grace
> * Alarm Time: XX:XX XX
> * Local Time: XX:XX XX
> * Snooze Duration: XX MIN
> * Sunrise/Sunset Duration: XX MIN
> * Current Mode: XXXXX
> * CW Color: XXXX 
> > Note: CW stands for Color Wheel and BT CW stands for BlueTooth Color Wheel (the color picker option using the BluefruitConnect App)
> * Back

> Change Settings Warning Page: SKIPPED
> "to edit the values, select enter and use the up to increase the value, down to decrease the value, left and right to switch between hrs minutes"
> * OKAY

> Change Settings: Grace
> * Alarm Time: XX:XX XX
> * Local Time: XX:XX XX
> * Snooze Duration: XX MIN
> * Sunrise/Sunset Duration: XX MIN
> * Current Mode: XXXXX
> * CW Color: XXXX 
> > Note: CW stands for Color Wheel and BT CW stands for BlueTooth Color Wheel (the color picker option using the BluefruitConnect App)
> * Back & Save


## Diagrams for Updating Values

Change Settings Page
<img src="https://user-images.githubusercontent.com/44876776/116794550-ba77d380-aa9b-11eb-8d59-c74fae55875c.png" width="900">

Change Color
<img src="https://user-images.githubusercontent.com/44876776/116794678-d7f96d00-aa9c-11eb-9408-ced1f39151e2.png" width="450">

Change Mode
<img src="https://user-images.githubusercontent.com/44876776/116794772-b5b41f00-aa9d-11eb-9c27-7297a4a7190e.png" width="450">

## Bluetooth Navigation

Using the Bluefruit Connect App found here, https://learn.adafruit.com/bluefruit-le-connect, users can access the Control Pad to navigate through settings and make changes. 

**Using the Control Pad**

<img src="https://user-images.githubusercontent.com/72053995/116593685-5a442e80-a8ef-11eb-9c83-a07169329832.PNG" width="450">

_An image of the Control Pad._

Controls are as follows.
| User Input  | Action Performed |
| ------------- | ------------- |
| Up Arrow  | Moves Cursor Up |
| Down Arrow  | Moves Cursor Down |
| Left Arrow  | Moves Cursor Left |
| Right Arrow  | Moves Cursor Right |
| 1 Button  | Selects or Confirms Action |
| 2 Button  | Sleep |
| 3 Button  | Snooze |

Technical notes:
Inputs sent to Bluefruit via UART in the following format: `[ ‘!’ ] [ ‘B’ ] [ buttonNumber ] [ push/pull ]`

**Using the Color Picker**

Setting the Color Wheel Color

<img src="https://user-images.githubusercontent.com/44876776/116626466-43b2cd00-a919-11eb-84e1-549f69b6aa27.PNG" width="450">

_An image of the Color Picker._

Use the color wheel and slider to select your desired color. Then press "Send Selected Color" to display this color on the Alarm Clock's LEDs.

Technical notes:
Press Send to send the chosen color's red, green, and blue values to Bluefruit via UART in the following format: `[ ‘!’ ] [ ‘C’ ] [ byte r ] [ byte g ] [ byte b ]`



