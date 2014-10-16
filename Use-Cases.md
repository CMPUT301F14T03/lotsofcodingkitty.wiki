## Use Cases Table of Contents
Exceptions
1. There are no questions found
2. Server is down

Use Cases
1. Browse questions
2. View question details
3. View answers
4. View by upvotes
5. View by filter
6. View number of answers to a question
7. Upvote a question
8. Upvote answers
9. View cached questions and answeres
10. Search
11. 

## Exception Paths
|Name|Excpetion Path|
|----|--------------|
|EP1|1.There are no questions found 
|   |1.1 System displays to user “No questions to display”|
|EP2| 1.Server is down
|   | 1.1 System displays to user "Cant connect to server"*|

## Use Cases
|UC1|   |
|---|---|
|Use case name:|Browse questions
|Scenario:|Actor opens up application to see questions, latest/newest by default
|Triggering event:|Actor wants to view question list
|Brief description:|Allows Actor to view a list of questions that have been posted by themselves or other actors
|Actors:|User
|Preconditions:|Server must be available
|Postconditions:|System must display question list
|Input:|User wants to see questions
Output:|System displays question list on screen, latest/newest by default
Normal Execution Path|1. Actor opens application
||2. System loads list of questions, latest/newest by default
||3. System displays questions, latest/newest by default
||4. Actor scrolls through questions
Exception Path :|EP1
||EP2

UC2||
|-----|----|
Use case name:|View question details
Scenario:|Actor opens up a question thread to see its answers and replies
Triggering event:|Actor wants to view details of a question
Brief description:|Allows User to view the details of a question, eg. a list of answers.
Actors:|User
Input:|Actor selects a question from the question list
Output:|Displays details of selected question and answers to that question.
Normal Execution Path|1. Actor invokes UC1
||2. Actor selects a question to view details
||3. System loads the selected question and the details
||4. System displays all details of selected question
||5. Actor reads through question details
Exception Path :|EP1
||EP2

UC3||
|----|----|
Use case name:|View answers
Scenario:|Actor opens up a question thread to see its answers and comments
Triggering event:|User wants to view answers to the selected question
Brief description:|Allows Actor to view the list of answers to the selected question.
Actors:|User, Actor
Input:|Actor selects a question from the question list
Output:|Displays details of selected question and answers to that question.
Normal Execution Path|1. Actor invokes UC2
||2 System displays answers to question.
||3. Actor reads answers to that question
Exception Path :|EP1
||EP2

UC4||
|----|----|
Use case name:|View by upvotes
Scenario:|Actor selects option to filter questions by score
Triggering event:|Actor wants to view list of questions filtered by score
Brief description:|Allows Actor to view the list of questions by descending scores
Actors:|User
Input:|User selects the option to filter questions by score
Output:|List of questions filtered by descending scores.
Normal Execution Path|1. Actor invokes UC1
||2. System presents a menu of ways to sort the questions
||3. Actor selects to sort by upvotes
||4. System sorts the question list according to score
||5. System displays the sorted list on the screen from highest to lowest.
||6. Actor scrolls through sorted list
Exception Path :|EP1
||EP2

|UC5||
|----|----|
Use case name:|View by filter 
Scenario:|Actor selects option to filter questions by upvotes, popularity, favorites, date, or has picture
Triggering event:|Actor wants to view list of filtered questions
Brief description:|Allows Actor to view the list of filtered questions by descending criteria
Actors:|User
Input:|Actor selects the option to filter questions by
Output:|List of filtered questions
Normal Execution Path|1. Actor invokes UC1
||2. System presents a menu of ways to sort the questions
||3. Actor selects a filter option
||4. System filters the question list according upvotes, popularity, favorites, date, or has picture
||5. System displays the filtered list on the screen:
||5.1. Up votes score: from highest to lowest.
||5.2. Favorites : Actor selected favorites, by time favorited
||5.3. Date : by most recent to oldest
||5.4. Has pic : by most recent to oldest
Exception Path :|EP1
||EP2

UC6||
|----|----|
Use case name:|View number of answers to a question.
Scenario:|Actor chooses a question and wants to know how many answers it has.
Triggering event:|Actor wants number of answers to a question
Brief description:|Allows user to view the amount of answers to a question.
Actors:|User,System
Input:|Actor selects a question from the question list
Output:|Displays details of selected question and answers to that question.
Normal Execution Path|1.1 Actor invokes UC1
||1.2 System loads questions and number of answers associated with each question
||1.3 System displays answer count along with question topic
||2.1 Actor invokes “View question details” use case
||2.2 The number of answers associated with question selected will be displayed along with details
Exception Path :|EP1
||EP2

UC7||
|---|---|
Use case name:|Upvote question 
Scenario:|User thinks question shoud be upvoted.
Triggering event:|User upvotes a question.
Brief description:|When a user believes that a question should be more popular, they can upvote the question
Actors:|User
Input:|User wants to upvote a question
Output:|Question becomes upvoted and the counter is updated
Normal Execution Path|1. User invokes UC1
||2. User upvotes question
||3. System reloads the score taking new upvote into account
||4. System displays new score
Exception Path :|EP1
||EP2

UC8||
|---|---|
Use case name:|Upvote answers 
Scenario:|User finds an answer they want to upvote.
Triggering event:|User finds an answer they want to upvote.
Brief description:|When users browse answers to questions and they find an answer that they like, the user can upvote it.
Actors:|User
Input:|User wants to upvote a answer.
Output:|Increments the score on an answer
Normal Execution Path|1. Actor invokes UC2
||2. Actor upvotes an answer
||3. System reloads the score taking new upvote into account
||4. System displays new score
Exception Path :|EP1
||EP2

UC9||
|---|---|
Use case name:|View cached questions and answers
Scenario:|User 
Triggering event:|User wants to view cached questions.
Brief description:|If there is a question or answer the user is interested but can't read it at the moment, they can indicate to the system that they want to view it later.
Actors:|User
Input:|User has cached questions and they want to view them.
Output:|Displays the list of cached questions and answers.
Normal Execution Path|1. Actor tells system to show cached questions and answers
||2. System loads and displays the questions that were indicated to be cached
||3. Actor scrolls through list
Exception Path :|2.1 No questions or answers have been cached.
||2.2 System displays,” No saved questions or answers”
||EP1

UC10||
|---|---|
Use case name:|Search
Scenario:|User wants to search for an item
Triggering event:|There is an item the user wants to search for.
Brief description:|The user can search for questions and answers using the search feature
Actors:|User
Input:|The user has a search keyword they want the system to look for.
Output:|Displays list of all related items to the keyword
Normal Execution Path|1. Actor invokes UC1
||2. Actor tells system to search a keyword
||3. System returns and displays a corresponding list of items that match the search terms
Exception Path :|3. There are no questions/answers with that keyword
||3.1 System displays “That keyword has retrieved 0 results”
||3.2 System prompts actor to enter a new keyword
||EP2

UC11||
|---|---|
Use case name:|Cache read questions and answers
Scenario:|User sees a question or answer they will want to read later.
Triggering event:|User doesn't want to read an answer or question now but they will later
Brief description:|If a user see a question or answer they want to read but they can't at the moment, they can cache it to read it later.
Actors:|User
Input:|User has a question or answer they want to save for later.
Output:|System saves the question or answer on the user's system to be viewed later.
Normal Execution Path|1. Actor invokes UC2
||2. System saves the selected question to local cache file
||3. System notifies the user that it has been saved.
Exception Path :|2. Devices attempts to save selected question object to local cache file
||2.1 Device memory is full. Display error “Memory is full”
||EP1
||EP2

UC12||
|---|---|
Use case name:|Post question
Scenario:|The Author wants to ask a question
Triggering event:|The Author has a question to post
Brief description:|The system allows Authors to post questions.
Actors:|Author
Input:|Author has a question to post
Output:|The system displays the new question for all users to see.
Normal Execution Path|1. Author invokes UC1
||2. Author tells the system they want to post a question.
||3. The system prompts the author to provide a username,subject title and body of question.
||4. The Author provides the details.
||5. The system creates the question and refreshes the question lists for all other users
Exception Path :|4 The author doesn't provide a username or subject title or body of question.
||4.1 The system prompts the author for the missing information.
||5. The user is not currently connected to the internet
||5.1 The system creates the question but stores it on the users device.
||5.2 When the device becomes connected to the internet, the system uploads the question
||EP2

UC13||
|---|---|
Use case name:|Post answer
Scenario:|Author sees a question that they can answer
Triggering event:|Author wants to post an answer to a question
Brief description:|When authors post questions, other authors can post answers to these questions.
Actors:|Author
Input:|Author has selected a question and has an answer to it.
Output:|The system displays the answer to the question
Normal Execution Path|1. Author invokes UC1
||2. Author invokes UC2
||3. Author tells the system that they want to create an answer.
||4. The system asks the author for username and answer.
||5. The author provides the system the details.
||6. The system updates the question with the answer.
Exception Path :|5. The author doesn't provide a username or answer.
||5.1 The system prompts the author for the missing detail.
||6. If the user device is not connected to the internet then the system stores the answer on the users device.
||6.1 Once the device gets connected to the internet, the system pushes the answer to the server.

UC14||
|---|---|
Use case name:|Comment on a question
Scenario:|User wants to comment on a question
Triggering event:|The user wants to comment on a question
Brief description:|Sometimes questions might need some clairfication, so the system allows users to comment on questions to help clairfy them.
Actors:|Author
Input:|The user selects a question to comment on.
Output:|The system updates the selected question with a comment.
Normal Execution Path|1. User invokes UC1
||2. User invokes UC2
||3. The user tells the system they want to comment on a question.
||4. The system prompts the user for a comment.
||5. The user provides the comment
||6. The system creates a comment for the selected question 
Exception Path :|5. The author doesn't provide a comment
||5.1 The system prompts the author for the missing comment.
||6. If the user device is not connected to the internet then the system stores the comment on the users device.
||6.1 Once the device gets connected to the internet, the system pushes the comment to the internet

UC15||
|---|---|
Use case name:|Comment on a answer.
Scenario:|User wants to comment on a answer.
Triggering event:|The user wants to comment on a answer.
Brief description:|Sometimes answers might need some clarification, so the system allows users to comment on answers to help clarify them.
Actors:|Author
Input:|The user selects an answer to comment on.
Output:|The system updates the selected answer with a comment.
Normal Execution Path|1. User invokes UC1
||2. User invokes UC2
||3. The user tells the system they want to comment on an answer.
||4. The system prompts the user for a comment.
||5. The user provides the comment
||6. The system creates a comment for the selected answer.
Exception Path :|5. The author doesn't provide a comment
||5.1 The system prompts the author for the missing comment.
||6. If the user device is not connected to the internet then the system stores the comment on the users device.
||6.1 Once the device gets connected to the internet, the system pushes the comment to the internet

UC16||
|---|---|
Use case name:|Mark questions as favorite.
Scenario:|User adds a question to their favorites list.
Triggering event:|The user wants to add a question to their favorites list.
Brief description:|If a user likes a particular question, the user can add the selected question to their favorites list.
Actors:|User
Input:|User selects a question to favorite.
Output:|The selected question is added to the user's favorite list.
Normal Execution Path|1. User invokes UC1
||2. User invokes UC2
||3. The user clicks on Favorite icon (a star) next to the question subject
||4. The system adds question to favorites list.
||5. The user is notified that a question had been added to their favorites list.
Exception Path :|3. The question exists in favorite list.
||3.1 Error message "This question is already favorited" is printed.

UC17||
|---|---|
Use case name:|Save favorited questions to local drive.
Scenario:|Favorite list is saved to internal storage.
Triggering event:|The user wants to add a question to their favorites list.
Brief description:|If a user likes a particular question, the user can add the selected question to their favorites list. Upon favoriting a question, the favorite list is automatically saved to internal storage.
Actors:|System
Input:|The selected question to favorite.
Output:|The selected question is added to the user's favorite list and saved to internal storage.
Normal Execution Path|1. User invokes UC1
||2. User invokes UC2
||3. User invokes UC16
||4. Favorite list is saved to internal storage.
Exception Path :|4.Memory in internal storage is full.
||4.1 Error message "Internal memory is full" is printed.

UC18||
|---|---|
Use case name:|Set username.
Scenario:|Username for an author is set.
Triggering event:|An author must have a username in order to post.
Brief description:|Upon wanting to post a question/answer/comment, the author is prompt to set a username that will be displayed in the post.
Actors:|Author
Input:|Author provides username.
Output:|Username will be displayed in the post once the author creates it.
Normal Execution Path|1. User invokes UC1
||2. User invokes UC2
||3. User invokes either UC12, UC13, UC14, or UC15.
||4. System prompts author to enter a username.
||5. User sets username.
Exception Path :|4.User tries to post without entering a username.
||4.1 Error message "Username is required to post. Please enter a username."

UC19||
|---|---|
Use case name:|Attach pictures to a question.
Scenario:|An image is attached to a question.
Triggering event:|The author wants to include an image to his/her question.
Brief description:|The author can attach either a photo taken with the default camera app or a file in memory to a question.
Actors:|Author
Input:|Author chooses attach a picture.
Output:|A picture will be displayed in the question following the body of the question.
Normal Execution Path|1. User invokes UC1
||2. User invokes UC12.
||3. User chooses option to attach an image.
||4. User takes a photo or chooses existing file to attach.
||5. System invokes UC22.
||6. Image is attached to question post.
Exception Path :|4.The image is not of a supported type.
||4.1 Error message "This image type not is supported."

UC20||
|---|---|
Use case name:|Attach pictures to an answer.
Scenario:|An image is attached to an answer.
Triggering event:|The author wants to include an image to his/her answer.
Brief description:|The author can attach either a photo taken with the default camera app or a file in memory to an answer.
Actors:|Author
Input:|Author chooses attach a picture.
Output:|A picture will be displayed in the answer following the body of the question.
Normal Execution Path|1. User invokes UC1
||2. User invokes UC13.
||3. User chooses option to attach an image.
||4. User takes a photo or chooses existing file to attach.
||5. System invokes UC22.
||6. Image is attached to question post.
Exception Path :|4.The image is not of a supported type.
||4.1 Error message "This image type not is supported."

UC21||
|---|---|
Use case name:|Device saves questions asked.
Scenario:|Question is saved to internal storage when it is created.
Triggering event:|Author posts a question.
Brief description:|When the author posts a question, the question is automatically saved to internal storage.
Actors:|Author
Input:|Author posts a question.
Output:|Question is saved to internal storage.
Normal Execution Path|1. User invokes UC1
||2. User invokes UC12.
||3. Question is saved to internal storage.
Exception Path :|3.Memory in internal storage is full.
||3.1 Error message "Internal memory is full" is printed.

UC22||
|---|---|
Use case name:|Ensure picture is less than 64KB.
Scenario:|System receives request to attach a picture to a post.
Triggering event:|Author wants to attach a picture.
Brief description:|When the author wants to attach a picture, the system needs to ensure the size is less than 64kb.
Actors:|Author
Input:|Author wants to attach a picture.
Output:|No output.
Normal Execution Path|1. User wants to attach a picture.
||2. System checks if picture is less than or equal to 64KB.
Exception Path :|2. Picture is greater than 64KB.
||2.1 Error message: "Size of image is too large; must not be greater than 64KB." is printed.


UC23||
|---|---|
Use case name:|Push/Pull comments, questions and answers when connected
Scenario:|System pushes/pulls comments, questions and answers when connected
Triggering event:| System gets connection to the server
Brief description:|When the system detects connection to the server, the System pushes/pulls comments, questions and answers when connected
Actors:| System
Input:| Server connection
Output:| Updated set of questions, answers, and comments
Normal Execution Path|1. User adds questions, answers, and/or comments that is stored locally until connection to server occurs.
||2. System continually checks connection to server.
||3. If System is connected, questions, answers, and comments are pushed to the server
||4. If System is connected, questions, answers, and comments are pulled from the server (updates all info)
Exception Path :| None. If no connection to Server, data is stored locally, by default.