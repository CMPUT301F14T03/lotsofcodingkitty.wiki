## Exception Paths
|Name|Exception Path|
|----|--------------|
|EP1|1.There are no questions found 
|   |1.1 System displays to user “No questions to display”|
|EP2| 1.Server is down
|   | 1.1 System displays to user "Cant connect to server"*|

## Use Cases
####UC1
|Name:|Browse questions|
|---|---|
|Status:|No server to load from
|Triggering event:|Actor wants to view question list
|Brief description:|Allows Actor to view a list of questions that have been posted by themselves or other actors
|Actors:|User, Author
|Preconditions:|Server must be available
|Postconditions:|System must display question list
|Input:| User tells system to load questions
Output:|System displays question list on screen, latest/newest by default
Normal Execution Path:|1. Actor opens application
||2. System loads list of questions, latest/newest by default
||3. System displays questions, latest/newest by default
Exception Path:|2. EP1
||2. EP2
Test Case:| [TC#1](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc1)

####UC2
Name:|View question details
|-----|----|
Triggering event:|Actor wants to view details of a question
Brief description:|System allows user to choose a question to view the details, eg. body text of the question
Actors:|User, Author
Input:|Actor selects a question from the question list
Output:|Displays details of selected question
Normal Execution Path:|1. Actor invokes UC1, UC8, UC23, UC24, or UC26
||2. Actor selects a question to view details
||3. System loads the selected question and the details
||4. System displays all details of selected question
Exception Path:|3. EP1
||3. EP2
Test Case:| [TC#2](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc2), [TC#3](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc3)

####UC3
Name:|View answers
|----|----|
Triggering event:|User wants to view answers to the selected question
Brief description:|System allows Actor to view the list of answers to the selected question.
Actors:|User, Author
Input:|Actor selects a question from the question list
Output:|Displays details of selected question and answers to that question.
Normal Execution Path:|1. Actor invokes UC2
||2. System displays answers to question
||3. Actor reads answers to that question
Exception Path:|2. EP1
||2. EP2
Test Case:| [TC#4](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc4), [TC#5](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc5)

####UC4
Name:|View by filter 
|----|----|
Triggering event:|Actor wants to view list of filtered questions
Brief description:|System allows Actor to view the list of filtered questions by descending criteria
Actors:|User, Author
Input:|Actor selects an option to filter questions
Output:|List of filtered questions
Normal Execution Path:|1. Actor invokes UC1
||2. System presents a menu of ways to sort the questions
||3. Actor selects a filter option
||4. System filters the question list according upvotes, date, location, or has picture
||5. System displays the filtered list on the screen:
||5.1. Up votes score: from highest to lowest.
||5.2. Date : by most recent to oldest depending on timestamp of question
||5.3. Has pic : by those that most recently have been added and have a picture
||5.4. Location: by those authors whose location is closest to the user
Exception Path:|4. EP1
||4. EP2mount
Test Description:| Tests if methods filter properly
Test Case ID:| [TC#28](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc28) [TC#29](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc29) [TC#30](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc30)

####UC5
Name:|View number of answers to a question.
|----|----|
Triggering event:|Actor wants to view the number of answers to a question
Brief description:|System allows user to view the number of answers to a question.
Actors:|User,System
Input:|Actor selects a question from the question list
Output:|Displays details of selected question and the number of answers to that question.
Normal Execution Path:|1.1 Actor invokes UC1
||2 Actor invokes UC2
||2.1 The number of answers associated with question selected will be displayed along with details
Exception Path:|2.1 EP1
||2.1 EP2
Test Case ID:| [TC#6](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc6)

####UC6
Name:|Upvote question 
|---|---|
Triggering event:|User upvotes a question.
Brief description:|When a user thinks a question is a good question, user can upvote so that others will be able to see that others have voted that the particular question is a good question to read
Actors:|User, Author
Input:|User wants to upvote a question
Output:|Question becomes upvoted and the counter is updated
Normal Execution Path:|1. User invokes UC2
||2. User upvotes question
||3. System reloads the score taking new upvote into account
||4. System displays new score
Exception Path:|2. EP1
||2. EP2
Test Description| Upvotes a question and asserts the count is one.
Test Case ID:| [TC#26](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc26)

####UC7
Name:|Upvote answers
|---|---| 
Triggering event:|User finds an answer they want to upvote.
Brief description:|When a user thinks an answer answered a question particularily good, user can upvote so that others will be able to see that others have voted that the particular answer is a good question to read
Actors:|User, Author
Input:|User upvotes an answer.
Output:|Increments the score on an answer
Normal Execution Path:|1. Actor invokes UC3
||2. Actor upvotes an answer
||3. System reloads the score taking new upvote into account
||4. System displays new score
Exception Path:|3. EP1
||3. EP2
Test Description:| Upvotes an answer and asserts the count is one.
Test Case ID:| [TC#27](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc27)

####UC8
Name:|View cached questions and answers
|---|---|
Triggering event:|User wants to view cached questions.
Brief description:|If there is a question or answer the user is interested but can't read at the moment, they can indicate to the system that they want to view it later regardless if they are offline or online.
Actors:|User, Author
Input:|User has cached questions and they choose to view them.
Output:|Displays the list of cached questions and answers.
Normal Execution Path:|1. User clicks on "User Home" icon from Main Screen
||2. User selects "Cached" from User Home Menu
||3. System loads the list of cached questions
Exception Path:|2. No questions or answers have been cached.
||2.1 System displays,” No saved questions or answers”
||2. EP1
Test Case ID:| [TC#7](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc7)

####UC9
Name:|Search
|---|---|
Triggering event:|There is an item the user wants to search for.
Brief description:|The user can search for questions and answers inside the server or on their local device
Actors:|User, Author
Input:| Actor enters a word in the search box.
Output:|Displays list of all related items to the keyword
Normal Execution Path:|1. Actor invokes UC1
||2. Actor tells system to search a keyword
||3. System returns and displays a corresponding list of items that match the search terms
Exception Path :|3. There are no questions/answers with that keyword
||3.1 System displays “That keyword has retrieved 0 results”
||3.2 System prompts actor to enter a new keyword
||3. EP2
Test Description:| Tries to search for some topics and asserts they're found
Test Case ID:| [TC#31](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc31)

####UC10
Name:|Post question
|---|---|
Triggering event:|The Author wants to post question
Brief description:|If an author would like to ask a question to other users, the system allows them to post a question on the forum
Actors:|Author
Input:|Author selects to write a question 
Output:|The system displays the new question for all users to see.
Normal Execution Path:|1. Author invokes UC1
||2. User clicks on "Ask" button.
||3. The system prompts the user to provide a username, subject title, and body of question.
||4. The Author provides the details for each field.
||5. The system creates the question and refreshes the question lists for all other users
||6. The system saves the question asked to a local "My Questions" file.
Exception Path:|4 The author doesn't provide a username or subject title or body of question.
||4.1 The system does not allow the user to post.
||5. The user is not currently connected to the internet
||5.1 The system notifies that the user is not connected to the online server and will save the question to be posted later
||5.2 The system creates the question and stores it on the users device.
||5.3 When the device becomes connected to the internet, the user can upload the saved question
Test Description:| Posts a question and asserts the size of the question list to one.
Test Source:|[testPostQuestion](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java) 
Test Case ID:| [TC#8](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc8), [TC#9](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc9)

####UC11
Name:|Post answer
|---|---|
Triggering event:|Author wants to post an answer to a question
Brief description:|When authors post questions, other authors can post answers to these questions.
Actors:|Author
Input:|The Author selects a question to answer.
Output:|The system displays the answer to the question
Normal Execution Path:|1. Author invokes UC1
||2. User invokes UC2
||3. User clicks on "+Answer" button
||4. The system prompts the user for username and answer.
||5. The user fills each field in the dialog prompt.
||6. The system updates the question with the answer.
Exception Path:|5. The author doesn't provide a username or answer.
||5.1 The system does not allow the user to post an answer.
||6. If the user device is not connected to the internet then the system stores the answer on the users device.
||6.1 Once the device gets connected to the internet, the system pushes the answer to the server.
Test Case ID:| [TC#10](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc10), [TC#11](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc11), [TC#12](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc12)

####UC12
Name:|Comment on a question
|---|---|
Triggering event:|The user wants to comment on a question
Brief description:|Sometimes questions might need some clairfication, so the system allows users to comment on questions to help clairfy them.
Actors:|Author
Input:|The user selects a question to comment on.
Output:|The system updates the selected question with a comment.
Normal Execution Path:|1. User invokes UC1
||2. User invokes UC2
||3. User clicks on Comment icon or question text
||4. System loads comment View
||5. User clicks on the "+Comment" button
||6. The user fills each field in the dialog prompt.
||7. The system updates the question with the comment.
Exception Path:|5. The author doesn't provide a comment
||5.1 The system does not let the user post a comment.
||6. If the user device is not connected to the internet then the system stores the comment on the users device.
||6.1 Once the device gets connected to the internet, the system pushes the comment to the internet
Test Case  ID:| [TC#13](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc13), [TC#14](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc14), [TC#15](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc15)

####UC13
Name:|Comment on an answer.
|---|---|
Triggering event:|The user wants to comment on a answer.
Brief description:|Sometimes answers might need some clarification, so the system allows users to comment on answers to help clarify them.
Actors:|Author
Input:|The user selects an answer to comment on.
Output:|The system updates the selected answer with a comment.
Normal Execution Path:|1. User invokes UC1
||2. User invokes UC2
||3. User clicks on the Comment Answer Icon or Answer text.
||4. System loads comment View
||5. User clicks on the "+Comment" button
||6. The user fills each field in the dialog prompt.
||7. The system updates the answer with the comment.
Exception Path:|5. The author doesn't provide a comment
||5.1 The system does not let the user post a comment
||6. If the user device is not connected to the internet then the system stores the comment on the users device.
||6.1 Once the device gets connected to the internet, the system pushes the comment to the internet
Test Case ID:| [TC#16](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc16), [TC#17](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc17), [TC#18](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc18)

####UC14
Name:|Mark questions as favorite.
|---|---|
Triggering event:|The user wants to add a question to their favorites list.
Brief description:|If a user likes a particular question, the user can add the selected question to their favorites list.
Actors:|User, Author
Input:|User selects a question to favorite.
Output:|The selected question is added to the user's favorite list.
Normal Execution Path:|1. User invokes UC1
||2. User invokes UC2
||3. The user clicks on Favorite icon (a star).
||4. Favorite icon gets filled in.
Exception Path:|3. The question exists in favorite list.
||3.1 Favorite icon fills in and is unclickable.
Test Case ID:| [TC#19](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc19)

####UC15
Name:|Save favorite questions to local drive.
|---|---|
Triggering event:|The user wants to add a question to their favorites list.
Brief description:|If a user likes a particular question, the user can add the selected question to their favorites list. Upon favoriting a question, the favorite list is automatically saved to internal storage.
Actors:|System
Input:|The selected question to favorite.
Output:|The selected question is added to the user's favorite list and saved to internal storage.
Normal Execution Path:|1. User invokes UC14
||2. Favorite list is saved to internal storage.
Exception Path :|2.Memory in internal storage is full.
||2.1 Error message "Internal memory is full" is printed.
Test Case ID:| [TC#19](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc19)

####UC16
Name:|Set username.
|---|---|
Triggering event:|An author must have a username in order to post.
Brief description:|Upon wanting to post a question/answer/comment, the author is prompt to set a username that will be displayed in the post.
Actors:|Author
Input:|Author provides username.
Output:|Username will be displayed in the post once the author creates it.
Normal Execution Path:|1. User invokes either UC10, UC12, UC13, or UC14.
||4. System prompts user to enter a username.
||5. User sets username.
Exception Path:|4.User tries to create username that is too long (>156 characters).
||4.1 Error message "Username too long. Please enter a username that is less than 156 characters."
Test Case ID:| [TC#21](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc21), [TC#22](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc22), [TC#23](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc23)

####UC17
Name:|Attach pictures to a question.
|---|---|
Triggering event:|The author wants to include an image to his/her question.
Brief description:|The author can attach either a photo taken with the default camera app or a file in memory to a question.
Actors:|Author
Input:|Author chooses attach a picture.
Output:|A picture will be displayed in the question following the body of the question.
Normal Execution Path:|1. User invokes UC1
||2. User invokes UC10.
||3. User chooses option to attach an image.
||4. User takes a photo or chooses existing file to attach.
||5. System checks if picture is less than 64KB
||6. Image is attached to question post.
Exception Path:|4 The image is not of a supported type.
||4.1 Error message shown on display "This image type not is supported."
||5. Picture is larger than 64KB
||5.1. Error message shown on display "That image is too large. Choose a picture less than 64KB"
||5.2 System prompts to attach another picture
Test Description:| Adds picture to question and asserts picture is attached.
Test Case ID:| [TC#32](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc32)

####UC18
Name:|Attach pictures to an answer.
|---|---|
Triggering event:|The author wants to include an image to his/her answer.
Brief description:|The author can attach either a photo taken with the default camera app or a file in memory to an answer.
Actors:|Author
Input:|Author chooses to attach a picture.
Output:|A picture will be displayed in the answer following the body of the question.
Normal Execution Path:|1. User invokes UC1
||2. User invokes UC11.
||3. User chooses option to attach an image.
||4. User takes a photo or chooses existing file to attach.
||5. System checks if image is less than 64KB
||6. Image is attached to question post.
Exception Path:|4.The image is not of a supported type.
||4.1 Error message "This image type not is supported."
||5. Picture is larger than 64KB
||5.1. Error message shown on display "That image is too large. Choose a picture less than 64KB"
||5.2 System prompts to attach another picture
Test Description:| Adds picture to answer and asserts picture is attached.
Test Case ID:| [TC#33](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc33)

####UC19
Name:|Pull comments, questions and answers when connected
|---|---|
Triggering event:| System gets connection to the server
Brief description:|When the system detects connection to the server, the System pulls comments, questions and answers when connected
Actors:| User, Author
Input:| Application is connected to Server
Output:| Updated set of questions, answers, and comments
Normal Execution Path|1. User selects option to sync all posts.
||2. System checks for connection to server.
||3. If System is connected, questions, answers, and comments are pulled from the server 
Exception Path:| None. If no connection to Server, data is stored locally, by default.
Test Description:| Loads from server and asserts the load is not null.
Test Case ID:| [TC#34](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc34)

####UC20
Name:|View favorites
|---|---|
Triggering event:| Actor wants to view the questions they have favorited
Brief description:| Allows Actor to view their favorited questions separate from other questions
Actors:| User, Author
Input:| Actor tells system to view favorited questions 
Output:| Favorited questions from device memory is loaded on to the screen
Normal Execution Path:|1. User clicks on User Home icon from Main Screen
||2. System loads User Home Menu
||3. User selects "Favorites" from the User Home Menu
||4. System loads the list of favorited questions
Exception Path:| 2. There are no favorited questions
||2.1 Nothing is displayed in the ListView||
Test Case:| [TC#20](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc20)

####UC21
Name:|View posted questions
|---|---|
Triggering event:| Author wants to view the questions they have favorited
Brief description:| Allows Author to view their previously posted questions separate from other questions
Actors:| Author
Input:| Actor tells system to view posted questions 
Output:| Posted questions from device memory is loaded on to the screen
Normal Execution Path:|1. User clicks on User Home icon from Main Screen
||2. System loads User Home Menu
||3. User selects "My Questions" from the User Home Menu
||4. System loads the list of posted questions
Exception Path:| 2. There are no posted questions
||2.1 Nothing is displayed in the ListView||
Test Case:| [TC#24](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc24)

####UC22
Name:|Push comments, questions and answers when connected
|---|---|
Triggering event:| System gets connection to the server
Brief description:|When the system detects connection to the server, the System pushes comments, questions and answers when connected
Actors:| System
Input:| Server connection
Output:| Updated set of questions, answers, and comments
Normal Execution Path:|1. User adds questions, answers, and/or comments that is stored locally until connection to server occurs.
||2. System continually checks connection to server.
||3. If System is connected, questions, answers, and comments are pushed to the server
Exception Path:| None. If no connection to Server, data is stored locally, by default.
Test Case ID:| [TC#35](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc35)

####UC23
Name:|View "to-read" questions
|---|---|
Triggering event:| Author wants to view the questions they have marked to read later
Brief description:| Allows Author to view their previously posted questions separate from other questions
Actors:| Author
Input:| Actor tells system to view saved questions 
Output:| Saved questions from device memory is loaded on to the screen
Normal Execution Path:|1. User clicks on User Home icon from Main Screen
||2. System loads User Home Menu
||3. User selects "To Read" from the User Home Menu
||4. System loads the list of "to-read" questions
Exception Path:| 2. There are no "to-read" questions
||2.1 Nothing displayed in the ListView||
Test Case ID:| [TC#25](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc25)

####UC24
Name:|Save "to-read" questions
|---|---|
Triggering event:| Author wants to view the questions they have marked to read later
Brief description:| Allows Author to view their previously posted questions separate from other questions
Actors:| Author
Input:| Actor tells system to view saved questions 
Output:| Saved questions from device memory is loaded on to the screen
Normal Execution Path:|1. User long-clicks on a question from the Main Screen
||2. System asks the user if they wish to save question "to-read"
||3. User selects "OK" from the dialog prompt
||4. System saves the question to local "to-read" file
Exception Path:| 4. Memory in internal storage is full.
||4.1 Error message "Internal memory is full" is printed.|
Test Case ID:| [TC#37](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc37) 

####UC25
Name:|Save questions that have already been read
|---|---|
Triggering event:| Author wants to view the questions they have already read previously
Brief description:| Allows Author to view their previously read questions
Actors:| Author
Input:| Actor tells system to view saved questions 
Output:| Saved questions from device memory is loaded on to the screen
Normal Execution Path:|1. User invokes UC2
||4. System saves the question to local "read" file
Exception Path:| 2. Memory in internal storage is full.
||2.1 Error message "Internal memory is full" is printed.|
Test Case ID:| [TC#36](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases#test-case-id-tc36)

####UC26
Name:|Attach location to a question.
|---|---|
Triggering event:|The author wants to include his/her location in a question.
Brief description:|The author can include his/her location using the GPS or by setting a city name.
Actors:|Author
Input:|Author chooses attach location.
Output:|The city name detected by GPS will appear.
Normal Execution Path:|1. User invokes UC1
||2. User invokes UC10.
||3. User chooses option to attach location.
||4. System finds location using GPS and displays city name.
||5. Image is attached to question post.
Exception Path:|3 GPS is not turned on.
||3.1 System will prompt user to turn on GPS
||4 No location is found
||4.1 System will display "Location not found"
||4.2 User can set his/her location by typing in the city name
Test Case ID:|[TC#38](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases-%28Part-4%29#test-case-id-tc38) [TC#39](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases-%28Part-4%29#test-case-id-tc39)

####UC27
Name:|Attach location to an answer.
|---|---|
Triggering event:|The author wants to include his/her location in an answer.
Brief description:|The author can include his/her location using the GPS or by setting a city name.
Actors:|Author
Input:|Author chooses attach location.
Output:|The city name detected by GPS will appear.
Normal Execution Path:|1. User invokes UC1
||2. User invokes UC11.
||3. User chooses option to attach location.
||4. System finds location using GPS and displays city name.
||5. Image is attached to answer post.
Exception Path:|3 GPS is not turned on.
||3.1 System will prompt user to turn on GPS
||4 No location is found
||4.1 System will display "Location not found"
||4.2 User can set his/her location by typing in the city name
Test Case ID:|[TC#40](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases-%28Part-4%29#test-case-id-tc40) [TC#41](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Test-Cases-%28Part-4%29#test-case-id-tc41)