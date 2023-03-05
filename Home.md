<html>
<body>

# App01: Distance Converter

## Description

This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements

### Features
The application:-

1. Outputs a heading with the name of the application and the name of the programmer.
2. Input feet, miles or metres and convert it into feet, miles or metres.
3. Can accept input and output in decimals.
4. Allows the users to select the from distance and the to distance and convert them.
5. Outputs the conversion of the input and the converted distance in the correct measurements selected.
6. Allows the user to make an additional conversion and loop the program.
7. Allow the user to close the application when they wish to close it as opposed to when they finish one conversion.

## UML Design

### Activity Diagram
![image](https://user-images.githubusercontent.com/114746439/222970783-7390b7c8-3f00-41c7-ab3b-f9e0b71ae5a2.png)
The application is designed to restart again if the user wishes to make another conversion. Along with options to close when they want to. Hence the center option to close the application and why the diagram is a loop.

Class Diagram
![image](https://user-images.githubusercontent.com/114746439/222974684-84afe2bf-4a38-4c4d-a2a6-b315895c8a74.png)

Required Screen Shots
Screen Shot 1
![image](https://user-images.githubusercontent.com/114746439/222163717-b76dc787-a757-4ea8-bf5d-b66cf02259de.png)


Screen Shot 2
When selecting a program, it loops the user back to the start and encourages them to try again.
![image](https://user-images.githubusercontent.com/114746439/222966673-5f00b369-7c1b-4745-adc7-ce733b53a755.png)


Screen Shot 3
The screen shots below shows the user can close the application when they want, return to the start of the application and loop around to make another application.
![image](https://user-images.githubusercontent.com/114746439/222965582-091e14d5-a88f-41ba-92a8-cff385601218.png)


## Feature Testing

### Unit Testing
Testing to see if conversions to different distances work.
![image](https://user-images.githubusercontent.com/114746439/222965176-afdad37c-64e2-48c9-af1f-36e84f284ce7.png)


### Black Box Testing
Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Miles to Feet | miles = 2 | 10560 | 10560  |  Results as expected
02 | Feet to Miles | feet = 10560 | 2 | 2  |  Results as expected
03 | Miles to Metres | metres = 2.0 | 3218.68 | 3218.68  |  Results as expected
04 | Metres to Miles | metres = 3218.68 | 2 | 2  |  Results as expected
05 | Metres to Feet | metres = 2.0 | 6.56168 |  6.56168 |  Results as expected
06 | Feet to Metres | feet = 6.56168 | 2 |  2 |  Results as expected
07 | Feet to Feet | feet = 1 | 1 |  1 |  Results as expected
08 | Metres to Metres | metres = 1 | 1 |  1 |  Results as expected
09 | Miles to Miles | miles = 1 | 1 |  1 |  Results as expected
	
## Evaluation
The student should add five limitations or useful extensions that could be added to the application

I added an option to close the application when a user is done. I did this using a close command which the user can select at any point in the application. The users does not need to close the application only when they finish a calculation and can choose when they are done.

Currently, my application is only text based. I would like to have, if I had more time, made it have a UI. Maybe having drop down boxes where a user can select the measurements from a list as opposed to having to press numbers between 1 and 4 for their choices. In addition, they could have ext boxes to type in their measurements instead of having to go back and forth when navigating their application. This isn't very user friendly and can be tedious if a user makes a typo when using the application. If I had more time to learn, I would have liked to have made a UI to make the app easier to navigate and use.

I wanted the app to be used multiple times by a user. Whenever you use a caluculator, you don't always just do a single calculation. You often do multiple. Adding an option to close the application at the user's will as opposed to the user completing their calculation and it finishing. This gives the user greater control. Additionally, if the user makes an error and selects the close option by mistake, they can return to the main menu. Allowing more freedom and user friendly navigation.

Due to time restraints and personal issues, I was unable to get an error message to appear when a user entered an incorrect input or selected an option that was unavailable. If I split the method into multiple sections instead of the application moving forward and requesting the next set of data, I could have created a method that would stop the user from progressing until they entered the correct information. Possibly making use of a while loop or 

I made use of If and Else If statements for calculations whilst using Switch statements for the UI. Due to the amount of calculation options the application has to perform, I should have made use of Switch 