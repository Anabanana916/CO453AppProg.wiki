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

![image](https://user-images.githubusercontent.com/114746439/228969848-ee2b725c-0574-452c-b5a1-8d634e80b041.png)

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

### You cannot like or comment on the posts
Due to how this application has been made, users cannot interact with posts. You cannot like or comment on the posts. This is a very key feature across all social media platforms so lacking this feature makes this application very bland a poor option for social media. Interactions and activity drive social platforms. If I were to redo this application, I would make a web based UI so users can interact with posts since this console version makes interactions very difficult.

### Minimum and Maximum characters
To reduce spam, social media platforms use character limits. Implementing a minimum and maximum character or word limit would be a useful function to add to the application. Possibly being implemented through an if else statement and looping around to the user making the post whilst they do not meet the minimum conditions. However, this could be flexible for the image posts so users can post an image without text but the minimum character/ word count would apply to message posts.

### Images not actual files
Due to this application being console based, you cannot upload actual images through posts. I typed out the image file type as part of the test. Whilst it displays that data correctly, it's not really an image. If I remade this application as a web application as opposed to console, I could look to add a feature where users can upload and post actual images and not just text made to look like image files.

### View profiles
On social media platforms, you can click on a user and see their posts on their profile. This application does not have that feature. You can only see posts made. If I remade this application as a web application, I could look to implement a feature that would allow for a user to click on an author profile to see their posts and display information the author wants on display. Perhaps even adding an option for users to customise their profiles to their own design preferences.

### Delete posts
With this application, users can only make posts. There is no option to delete a post. I could add an additional options which allows a user to go through their own previous posts and delete the post they want gone. This could easily be done in console or web application had I had the time to develop these options.