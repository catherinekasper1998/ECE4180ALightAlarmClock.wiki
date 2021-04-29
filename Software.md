## Our Branches

Active Branches:
* main (Travor)
* settingsPageActually (Grace)
* TogglingOffOfSettings

Old Branches:



## List of Functions

* char* getCurrentMode()
    * fdafds
* void updateCursor()
* void viewSettingsScreen()
* void changeSettingsScreen()
* void menuScreen()
* void homeScreen()
* void editVariable()
* void updatingAlarm()
* void updatingLocal()
* void updatingSnooze()
* void updatingSun()
* void updatingMode()
* void selection()
* int main()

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



