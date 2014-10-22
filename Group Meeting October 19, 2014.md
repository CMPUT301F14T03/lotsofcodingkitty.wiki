##Table Of Content
|Topics|
|----------------|
[Attendance](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#attendance)|
[UML And OOA](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-10-19-2014#uml-and-ooa)|
[J-Unit Tests](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-10-19-2014#j-unit-tests)|
[Use Cases (Requirements)](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-10-19-2014#use-cases-requirements)|
[Requires Research](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-10-19-2014#requires-research)|
[Group Organization](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-10-19-2014#group-organization)|
[To-do](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-10-19-2014#to-do-for-october-22-2014)|
[Requires Clarification](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-10-19-2014#requires-clarifications-ask-victor-or-dr-hindle)|

## Attendance
* Members that attended were: Carly, Dominik, Eric, Josh, Ruby and Theo

[Return to top](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#table-of-content)

## UML And OOA
* Separate the data manager into two.  One that handles local device data management and one that handles server side data management.
* Interface
    * New data managers now implement an interface for saving and loading.
    * The interface is called by the controller.
* Move the sorting functionality so that it is no longer associated with the post controller.  The views that require sorting will now call the class used for sorting the view's lists.
* Updated and uploaded a revised version of the UML based on Victor's feedback.  

[Return to top](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#table-of-content)

## J-Unit Tests
* Test cases need textual descriptions at the beginning of the J-Unit that will communicate what the test suite is testing.
* Need to add messages to the assert() statements so that we know which test fails.
* Need to add test functionality for exception paths.
* Need to add test functionality for views.  

[Return to top](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#table-of-content)

## Use Cases (Requirements)
* Need to remove redundancy from our use case list.  Ruby and Carly will do the preliminary revision.
* Need to remove incorrectly identified use cases eg. Ones that are system controls.
* Need to indicate how views will be tested eg. View-able on an emulator or an Android device.  

[Return to top](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#table-of-content)

## Requires Research
* Elastic search.  How does the server actually function?  What is it capable of?  

[Return to top](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#table-of-content)

## Group Organization
* Communication.  Everyone should be pro-active in updating and ensuring he/she knows what is going on.
* Group meetings should have more focus and time should be used more efficiently to discuss important topics.  Meeting agenda should be followed closely and issues not immediately fixed should be saved for the next meeting or resolved outside of official meetings.
* Shortened group meetings after the meeting with Victor on Wednesday's.  We will decide if a longer meeting is warranted during this time.
* Issues will be self-assigned but everyone **must** be familiar with all aspects of the project.  In other words, if Dr. Hindle asks you about another part of the project that you are not currently working on, you should be able to explain it.
* Scrum style issue tracking.  While everyone is responsible for having a hand and understanding every part, one person will be in charge of a specific part of the project.  
**eg.** Josh is in charge of UI but he will not necessarily be the only one working on it. Others will work on UI but Josh will answer for the UI and be responsible for whatever happens to the UI. Josh will work on other aspects of the project but will head UI.
* A member **will not** prevent other members from contributing to their current work.  Please understand that you're not the only one working on this project; if someone wants/feels like they can contribute to what you are currently working on, do not bogart your work.
* Everyone should make an attempt to contribute to project once a day (even if it's a small commit).  

[Return to top](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#table-of-content)

## To-do (for October 22, 2014)
* Select an issue(s) to work on.
* Research elastic search.  

[Return to top](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#table-of-content)

## Requires Clarifications (Ask Victor or Dr. Hindle)
* How does the server work?
* Is there a way to test views without running an emulation or running from an Android device?
* Clarify how our test suites are not actually J-Units.  

[Return to top](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Group-Meeting-October-19,-2014#table-of-content)