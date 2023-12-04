## Thursday, Oct. 25, 2023
### Attendance
- [X] Maggie
- [X] Abhishek
- [X] Aykhan
- [X] Ethan
- [X] Evelyn
- [X] Derrick
### Takeaways
* Make sure to document meeting minutes every meeting
* Review UI mockups
    * No need for sign up and login page, use anonymous authentication
* Split up work for Part 3
### Completed Tasks
* Create Android Studio base code for project
* Create corresponding Firebase database

## Sunday, Oct. 29, 2023
### Attendance
- [X] Maggie
- [X] Abhishek
- [X] Aykhan
- [X] Ethan
- [ ] Evelyn
- [X] Derrick

### Takeaways
* Ethan: Selecting tags for Items. Adding Tags when the Item is first created.
* Abhishek: Selecting multiple items at once.
* Aykhan: Filter Button and Functionality. Implement filter for each category as much as possible by Thursday.
* Derrick: Sorting Items. Implement sort for each category as much as possible by Thursday.
* Maggie: Adding Items to the ListView. Works on Edit Activity
* Evie: Deleting items and updating estimated total

### Completed Tasks
* Finish Firebase Authentication
* Setup main activity layout with images
* Create add/edit/view item xml
* Create edit tag dialog fragment

## Thursday, Nov. 2, 2023
### Attendance
- [X] Maggie
- [X] Abhishek
- [X] Aykhan
- [X] Ethan
- [X] Evelyn
- [X] Derrick

### Takeaways
* Reviewed finished work of each team member
* Clarified Part 3 requirements with TA

### Completed Tasks
* Continued working on assigned tasks
* Updated UI mockup according to TA feedback

## Sunday, Nov. 5, 2023
### Attendance
- [X] Maggie
- [X] Abhishek
- [X] Aykhan
- [X] Ethan
- [X] Evelyn
- [X] Derrick

### Takeaways
* Reviewed finished work of each team member
* Clarified what has been done for Part 3 (halfway checkpoint)
* Clarified what still needs to be done for Part 3 (Javadocs and tests)

### Completed Tasks
* Selecting multiple items
* Deleting items
* Sorting items
* Adding and editing items
* Applying tags
* UML class diagram

## Thursday, Nov. 9, 2023
### Attendance
- [X] Maggie
- [X] Abhishek
- [X] Aykhan
- [X] Ethan
- [X] Evelyn
- [X] Derrick

### Takeaways
* Clarified sorting and filtering by tags

### Completed Tasks
* Tests for code
* Debugging issues with Firebase and testing
* Filtering by date, make, description
* Adding and editing items
* Applying tags
* UML class diagram
-----------------------------------------------------------------------------
### PART 4 MEETING MINUTES STARTS:
## Thursday November 21, 2023

### Attendance
- [X] Maggie
- [X] Abhishek
- [X] Aykhan
- [X] Ethan
- [X] Evelyn
- [X] Derrick
## Disucssion:
- Disussion revolved around getting TA feedback after the demo and fixing errors that arose during the demo.
- TA implied that our UI should be updated before providing actual feedback email which allowed us to address UI during the Lab meeting
- Split up remaining 7 User Stories based on Risk level and team strengths and their prior knowledge from research over the reading week and previous user stories completed.
- Noticed during DEMO that the filtering fragments were not updating the tags properly in the firebase. Discussed on ways to fix.
## User stories Planned:
- Camera Functionality for taking photos with the camera to attach them to an item within the app
- Filtering by Tags (Multiple Tags at a time as address via TA part 2 feedback of our UI mockups and storyboard)
- Sorting by Tags User story as functionality for ascending and descending ordering was already implemented for other sorting techniques. Builds off of that.
## Planned Updates:
- Updating the UI functionality and looks to make color distinctions with the app apparent and indicators for the user more noticable (Tag selection indicator)
- Updating color scheme of the app UI elements
- Continue adding tests for the user stories completed due to the Firebase authentication causing them to fail due to assertion errors.
## Meeting Goals:
- Aykhan: Working on the user story for sorting by Tags, was assigned to work on it.
- Ethan: Working on filtering by Tags since he worked on previous Tag related user stories.
- Maggie: Working on updating UI elements in regards to TA feedback
- Abhishek: Working on researching camerax functionality for next sprint for scanning items using Google ML kit
- Evelyn: Working on camera User story as she did research on it over the reading week and is confident to implement it. Working on attaching these photos for items.
- Derrick: Working with TA advice for fixing UI tests due to firebase Authentication
## Ideas:
- Wondered if we should switch to using our own activity for logging in users for the specified user story. Idea was that we will remain to use firebase authentication.
## Completed:
- First sprint after reading week. First instance of a sprint planned. Last sprint completed on Thursday November 9, 2023. Nothing done over reading week, nothing new completed.

## Sunday November 26, 2023

### Attendance
- [X] Maggie
- [X] Abhishek
- [X] Aykhan
- [X] Ethan
- [ ] Evelyn
- [X] Derrick
## Discussion:
- Was the week after reading week and our second meetup of this project part 4 startup. Discussed TA feedback to address UI issues and start working on the high risk User Stories in regards to filtering and scanning.
## Meeting Goals:
- Assigned work Equally based on user stories
- Evelyn: Working on the Camera app functionality to attach photos from the camera to an item in the specified list. She worked on completing a photo fragment for selecting items to a specific list.
- Ethan: Working on updating the UML class diagram for the new classes added from the camera functionality and the updated filtering. Also updated UI storyboard to reflect the feedback from the TA to indicate that a user can filter by multiple Tags. Also worked on addressing TA feedback by adding more UI mockups which were missing from Part 2 to add to part 4.
- Aykhan: Working on the filtering user stories by writing tests and updating errors that occurred during the tests in regards to filtering by multiple keywords. Also discovered that the app crashes when the date input was incorrect. Also wanted to refine filtering to allow for multiple filters at a time.
- Abhishek: Working on researching the camera functionality and Google's AI machine learning kit to help work on scanning barcodes and filling in descriptions. Also worked with Maggie to input the scanning integer codes.
- Derrick: Working on fixing unique Login for each user and researching ideas to mock the Firebase anonymous authentication so that our tests can be ran more than once to help with our development.
- Maggie: Working on addressing TA feedback in regards to updating the UI elements to display date,cost,image,model,make,description since the TA said we are filtering based on those criteria. Also worked on refining UI element sizing for accessibility and changing the colour,text schemes.
## Completed:
- Fixed Item UI display to display all required information from TA feedback.
- Fixed UI storyboard and mockups to reflect TA feedback on missing UI mockups and filtering by multiple tags.
- Fixed Anonymous Authentication in regards to being able to mock a user to be able to run tests.
- Updated Filtering fragments to include listviews to allow users to search for elements in their item database with spaces, allowed for filtering user stories to be completed and allowed extra time for trying to filter items by multiple filters at a time.
## Thursday November 30, 2023

### Attendance
- [X] Maggie
- [X] Abhishek
- [X] Aykhan
- [ ] Ethan
- [X] Evelyn
- [X] Derrick

## Disucssion:
- Final meeting before the deadline on December 4 2023 at 4:00pm MST. Discussed on splitting up the remaining high risk user stories such as scanning and photo attachment.
- Sprint of the camera stories
- UI storyboards need to be updated 
- CRC cards need to be updated.
- UML diagram needs to be updated
- Javadocs need to be added
- Tests need to be fixed
## Meeting Goals:
- Evelyn: Finishing up user story on attaching photos and assisting with other photo attachment and firebase storage
- Ethan: Working on updating UI storyboard, mockups, CRC cards, also working on user story for selecting photos from gallery and storing in firebase
- Abhishek: Working on Scanning user stories, began working on serial number scanning and picked up barcode scanning user story
- Maggie: Continued on addressing TA UI feedback and began taking lead with the scanning user story to help assist Abhishek.
- Derrick: Continuing fixing bugs with login user story and firebase anonymous authentication
- Aykhan: Fixing bugs with filtering and continuing to find ways to implement multiple filters at the same time. Fixing date filter bugs and other filter layouts. 


