## Our Branches

Active Branches:
* main (Travor)
* settingsPageActually (Grace)
* TogglingOffOfSettings
* mergeTrevorAndGraceThursday (Grace and Trevor)

Old Branches:



## List of Functions

* `char* getCurrentMode()`
    * Returns the current mode in the form of a char*. Modes include: SLEEP, COLOR_WHEEL, RAINBOW, LIGHT_ON, and LIGHT_OFF.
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
* void editVariable()
    * DOES NOTHING FOR TESTING
* `void updatingAlarm()`
    * Function called when user is on the change settings screen and has called to change the alarm time. Bluetooth controller is used to have the user input hour, minute, and am/pm. It is then saved and set as the time for the alarm to go off.
* `void updatingLocal()`
    * Function called when user is on the change settings screen and has called to change the local time. Bluetooth controller is used to have the user input hour, minute, and am/pm. It is then saved and set as the local time.
* `void updatingSnooze()`
    * Function called when user is on the change settings screen and has called to change the snooze time. Bluetooth controller is used to have the user input a time in minutes for the  snooze duration to last.
* `void updatingSun()`
    * Function called when user is on the change settings screen and has called to change the sunset/sunrise time. Bluetooth controller is used to have the user input a time in minutes for the sunset/sunrise duration to last.
* `void updatingMode()`
    * Function called when user is on the change settings screen and has called to change the mode. Bluetooth controller is used to have the user cycle through the available modes.
* `void selection()`
    * Called when user presses '1' on the Bluetooth controller. Takes action depending on the cursor selection.
* `int main()`
    * FILL IN LATER

Thoughts? Make 1 .h file with all the helper functions to make this all clear?



## To do:

 - User interface controls 
> * Need to update local and alarm time properly
 - State Machine: variables and image
 - Alarm Clock Code: Trevor wrote code for the alarm clock 
 - merge all code version and figure out what our branches are
 - Alarm Sounds - trevor
 - State Machine Basic Flow - grace
> * Sleep Alarm and Time stuff - trevor
 - 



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
> * Snooze Time: XX:XX XX
> * Local Time: XX:XX XX
> * Sunrise/Sunset Time: XX:XX XX
> * Current Mode: XXXXX
> * CW Color: XXXX 
> > Note: CW stands for Color Wheel and BT CW stands for BlueTooth Color Wheel (the color picker option using the BluefruitConnect App)
> * Back

> Change Settings Warning Page: SKIPPED
> "to edit the values, select enter and use the up to increase the value, down to decrease the value, left and right to switch between hrs minutes"
> * OKAY

> Change Settings: Grace
> * Alarm Time: XX:XX XX
> * Snooze Time: XX:XX XX
> * Local Time: XX:XX XX
> * Sunrise/Sunset Time: XX:XX XX
> * Current Mode: XXXXX
> > Note: CW stands for Color Wheel and BT CW stands for BlueTooth Color Wheel (the color picker option using the BluefruitConnect App)
> * Back & Save


## Bluetooth Navigation

TO DO: Make a table Bluetooth Control, Button Control, Logical Navigation on Screen

Using the Bluefruit Connect App found here, https://learn.adafruit.com/bluefruit-le-connect, users can access the Control Pad to navigate through settings and make changes. 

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



