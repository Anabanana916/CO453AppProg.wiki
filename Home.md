<html>
<body>
# App01: Distance Converter

## Description

***



</a>Valid Black Box</h3>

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


</body>
</html>App01: Distance Converter
Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

User Requirements
Features
The application:-

Outputs a heading with the name of the application and the name of the programmer.
Input feet, miles or metres and convert it into feet, miles or metres.
Can accept input and output in decimals.
Allows the users to select the from distance and the to distance and convert them.
Outputs the conversion of the input and the converted distance in the correct measurements selected.
Allows the user to make an additional conversion and loop the program.
Allow the user to close the application when they wish to close it as opposed to when they finish one conversion.

Output an error message when an invalid distance is entered
Output an error message when an invalid unit choice is entered
Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application


Class Diagram
The student should add a Class diagram of their completed App01 here

Required Screen Shots
Screen Shot 1
![image](https://user-images.githubusercontent.com/114746439/222163717-b76dc787-a757-4ea8-bf5d-b66cf02259de.png)


Screen Shot 2
Entering an invalid distance. This should show a user entering an invalid number (a negative number or a number containing letters or symbols) and the system display a sensible error message and prompts the user again.

Screen Shot 3
Entering an invalid choice of distance unit. If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

Screen Shot 4
Screen shots showing that the outstanding features are working

Feature Testing
Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

Unit Testing

This screen shot needs replacing by the students own unit testing

Valid Black Box
Test No	Proposed Test	Data Entered	Expected Result	Actual Result	Comments
01	Miles to Feet	miles = 2.0	10560		
02	Feet to Miles	feet = 10560	2.0		
03	Miles to Metres	metres = 2.0	3218.69		
04	Metres to Miles	metres = 3218.69	2.0		
05	Metres to Feet	metres = 2.0	6.56168		
06	Feet to Metres	feet = 6.56168	2.0		
Invalid Black Box
Test No	Proposed Test	Data Entered	Expected Result	Actual Result	Comments
01	Invalid distance	miles = 1.0m	Error Message & repeat		
02	Invalid distance	miles = -50	Error Message & repeat		
03	Invalid unit choice	choice = 55	Error Message & & repeat		
Evaluation
The student should add five limitations or useful extensions that could be added to the application

I added an option to close the application when a user is done. I wanted the app to be used multiple times by a user. Whenever you use a caluculator, you don't always just do a single calculation. You often do multiple. Adding an option to close the application at the user's will as opposed to the user completing their calculation and it finishing. This gives the user greater control. Additionally, if the user makes an error and selects the close option by mistake, they can return to the main menu. Allowing more freedom and user friendly navigation.
I did this using a close command which the user can navigate to.

Currently, my application is only text based. I would like to have, if I had more time, made it have a UI. Maybe having drop down boxes where a user can select the measurements from a list as opposed to having to press numbers between 1 and 4 for their choices. In addition, they could have ext boxes to type in their measurements instead of having to go back and forth when navigating their application. This isn't very user friendly and can be tedious if a user makes a typo when using the application. If I had more time to learn, I would have liked to have made a UI to make the app easier to navigate and use.

Improvement, Extension or limitation
Improvement, Extension or limitation
Improvement, Extension or limitation