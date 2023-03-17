# Student Marks

## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade. The application will then be able to calculate simple statistics and also calculate and display a student grade profile.

## Basic Features
Output and display an application heading
Input a single mark for each of at least 10 students
Display a list of the students together with their mark and their grade
Calculate the minimum mark and the maximum mark
Calculate and display a grade profile (the percentage of students obtaining each grade)

## Ranges:

Mark Range | Grade | Classification
-- | -- | --
70-100 | A | First Class
60-69 | B | Upper Second Class
50-59 | C | Lower Second Class
40-49 | D | Third Class
0-39 | F | Fail

## Design
### UML: Use Case Diagram

![image](https://user-images.githubusercontent.com/114746439/225750282-102067a4-181b-4d0e-a491-ecb7d9f87a84.png)


## UML: Class Diagram

![image](https://user-images.githubusercontent.com/114746439/225879857-76f32ff0-c3d6-4a81-a3d4-d0fb1486a6b6.png)


## Testing
### Console Screen Shot

Display Grades

![image](https://user-images.githubusercontent.com/114746439/225752069-b1ab8c5e-13de-43f5-9fd0-7532530a7bd1.png)

Display Stats

![image](https://user-images.githubusercontent.com/114746439/225752109-bd6a9112-466b-4e47-9b37-292b5feccfb9.png)

Display Grade Profiles

![image](https://user-images.githubusercontent.com/114746439/225752178-97757434-0c70-40cf-af76-7bb0082aaad0.png)


## Results of Unit Testing

![image](https://user-images.githubusercontent.com/114746439/225894882-58b16796-4e99-45fa-8c0f-cbf59caf7d86.png)

## Evaluation

### Average Stat:

As you can see, when I tried to show the class average, it did not display correctly. It instead just shows 0. The code I used didn't correctly import the marks across to create an average. If I were to remake the app, I would need to look to make a calculation. Maybe using a const which takes in the input of a user and divides it by the number of students. Hopefully this would fix the issue.

### Input Number of Students:

With this application, you have a set number of students. You only enter in 10 grades for the 10 students. A possible improvement is to add an option that allows a user to enter the number of students in a class before giving them grades.

### User unable to set up students themselves

This application does not allow the user a method of setting up and saving the students in their class. I get to set the names of the students in the code but the user does not. Maybe an option that could be added is a method of creating an arraylist that saves user input data. Allowing the user to set up the names of students in their class. Possibly also adding a limitation to the number of students in a class so the user sees an error when they try to add to many students.
 
### Similar Grades can cause highest grade to not show

![image](https://user-images.githubusercontent.com/114746439/225757505-161fd617-871e-4c6b-890c-ef0baecfe532.png)
![image](https://user-images.githubusercontent.com/114746439/225757939-dcc94591-9e9c-4f3b-9528-a7ae4fed8bca.png)

You can see with the above screen shots, a number of students got the exact same grade. For some reason, this made the highest grade not show. I think the current code can only display the highest or lowest grade if only one person got that specific grade. Maybe an if statement and loop can be used to print multiple names if multiple students get the high or low mark.

### Subject Grades
The grades are not spectified for a specific subject. It would be interesting to have an option to enter and display grade for multiple subjects. Maybe having an option to compare who got the highest grade for each subject and having them displayed and seeing what a student's best and worst subject is.