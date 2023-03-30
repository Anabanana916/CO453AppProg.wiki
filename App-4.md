# App04: Social Network - Inheritance

## Description

This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!). This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter. In BlueJ version 6 it is discussed in chapters 10 and 11.

## Basic Features

The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-

     Add a message Post to the list of posts.
     Add a photo or image Post to the list of posts.
     Display all the posts with their comments and likes
     Use inheritance for all posts

## Design

### UML: Use Case Diagram

to be inserted by the student

### UML: Class Diagram

![image](https://user-images.githubusercontent.com/114746439/228957431-d2465347-f834-48e2-a658-ba64ce3eb97f.png)

## Testing

### Display default messages on feed
I created some messages to display on the feed by default.

![image](https://user-images.githubusercontent.com/114746439/228958803-378ab152-3fa1-4e67-a480-4593814786fb.png)

### Post Message

![image](https://user-images.githubusercontent.com/114746439/228959082-b324fa31-fd44-42a6-aeb5-7821e04fdfa5.png)

### Image Message

![image](https://user-images.githubusercontent.com/114746439/228959222-d966ed80-8907-4a0c-ae77-5271e5dc58f3.png)

![image](https://user-images.githubusercontent.com/114746439/228959181-cc012a6f-d391-4898-9224-3a5c6a46295c.png)

### Display both new post and image messages

![image](https://user-images.githubusercontent.com/114746439/228959328-401df50e-529a-4482-bbdb-332f12d81194.png)


## Black Box Testing

<!--StartFragment-->

Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Display default posts | Selected option 3, no input | Displays default posts on feed | Displays default posts on feed  | Results as expected 
02 | Post message | Input user name and message | Message displays on feed | Message displays on feed | Results as expected 
03 | Image post | Input user name, file and description | Display user name, file and description | Display user name, file and description | Results as expected 
04 | Display both new posts | create both an image and message post as before | Both will display | Both display | Results as expected 

<!--EndFragment-->


## Evaluation

The student should add five limitations or useful extensions that could be added to the application

    Improvement, Extension or limitation
    Improvement, Extension or limitation
    Improvement, Extension or limitation
    Improvement, Extension or limitation
    Improvement, Extension or limitation