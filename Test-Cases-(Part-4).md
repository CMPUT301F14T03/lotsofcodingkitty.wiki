# **Test Cases**

### **Test case ID: TC#1**

**Test case name**: View list of questions in the Main Activity

**Preconditions**:   
1. Server must be available  
2. Must be connected to server

**Flow**:

|Step|User|
|---|---|
1|Open application
3|MainActivity Screen: User can view a list of questions by scrolling
**Postconditions**:  
1. It must be verified that the user can see a list of questions  
2. It must be verified that the questions loaded are the same ones from the server

**Tests Associated**:  
[MainActivityUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java)  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[TestBrowseQuestions.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/TestBrowseQuestions.java)

***


### **Test case ID: TC#2**

**Test case name**: View question from MainActivity

**Preconditions**:  
1. Question must exist  
2. Must be able to connect to server

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Invoke UC1
2|Select Question
4|ViewQuestion Screen: View can see details of question
**Postconditions**:  
1. It must be verified that the question selected is the same displayed in ViewQuestion Screen.  
2. It must be verified that the question selected is saved in "Saved Questions"  
3. It must be verified that the question displayed is the same as the question pulled from the server.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)

***

### **Test case ID: TC#3**

**Test case name**: View question from UserListActivity

**Preconditions**:  
1. Question must exist  
2. Question must have been added to the user list

**Flow**:

|Step|User|
|---|---|
1|UserHome Screen: Select list to view
2|UserListActivity Screen: Select Question
4|ViewQuestion Screen: View can see details of question
**Postconditions**: 
1. It must be verified that the question selected is the same displayed in ViewQuestion Screen.  
2. It must be verified that the question selected is the same question loaded from file.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)

***

### **Test case ID: TC#4**

**Test case name**: View list of answer to question from MainActivity

**Preconditions**:  
1. Question must exist  
2. Answer must exist  
3. Must be able to connect to server

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question 
3|ViewQuestion Screen: View list of answers under question
**Postconditions**:  
1.It must be verified that the question selected is the same displayed in ViewQuestion Screen.  
2.It must be verified that the question selected is saved in "Saved Questions"  
3.It must be verified that the list of answers displayed is the same as the list in the question object.  
4.It must be verified that the list of answers displayed is the same as the list pulled from the server.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[QuestionModelTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/QuestionModelTest.java)
***

### **Test case ID: TC#5**

**Test case name**: View list of answer to question from UserListActivity

**Preconditions**:  
1. Question must exist  
2. Answer must exist

**Flow**:

|Step|User|
|---|---|
1|UserListActivity Screen: Select Question 
3|ViewQuestion Screen: View list of answers under question
**Postconditions**:  
1. It must be verified that the question selected is the same displayed in ViewQuestion Screen.  
2. It must be verified that the list of answers displayed is the same as the list in the question object.  
3. It must be verified that the question selected is the same question loaded from file.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[QuestionModelTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/QuestionModelTest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)
***
### **Test case ID: TC#6**

**Test case name**: View answer count to question

**Preconditions**:  
1. Question must exist  
2. Answer(s) must exist

**Flow**:

|Step|User|
|---|---|
2.1|ViewQuestion Screen: View answer count in question
**Postconditions**:  
1. It must be verified that the question selected is the same displayed in ViewQuestion Screen.  
2. It must be verified that the list of answers displayed is the same as the list in the question object.  
3. It must be verified that the answer count displayed is equal to the size of the list of answers.

**Tests Associated**:  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[QuestionModelTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/QuestionModelTest.java)  
[TestBrowseQuestions.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/TestBrowseQuestions.java)
***
### **Test case ID: TC#7**

**Test case name**: View list of saved questions

**Preconditions**:  
1. Question must exist  
2. Question must have been viewed before

**Flow**:

|Step|User|
|---|---|
1|UserHome Screen: Select "Saved Questions"
3|UserListActivity Screen: View list of questions 
**Postconditions**:  
1. It must be verified that the list of questions displayed is the same list of questions loaded from file.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)

***
### **Test case ID: TC#8**

**Test case name**: Post question online

**Preconditions**:  
1. Must be able to connect to server

**Flow**:

|Step|User|
|---|---|
2|MainActivity Screen: Create Question
4|Type in question details:
||*Subject = "What is the answer to life?"
||*Text Body = "The universe, and everything?"
||*Author = "Joe"
5|MainActivity Screen: View new question in list of questions
**Postconditions**:  
1. It must be verified that the question has filled in all question details.  
2. It must be verified that the question is saved to the server.  
3. It must be verified that the question is added to posted questions list and is saved to file.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[MainActivityUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java)

***
### **Test case ID: TC#9**

**Test case name**: Post question offline

**Preconditions**:  
1. No connection is found.

**Flow**:

|Step|User|
|---|---|
2|MainActivity Screen: Create Question
4|Type in question details:
||*Subject = "What is the answer to life?"
||*Text Body = "The universe, and everything?"
||*Author = "Joe"
5|MainActivity Screen: View new question in list of questions
**Postconditions**:  
1. It must be verified that the question has filled in all question details.  
2. It must be verified that the question is added to posted questions list and is saved to file.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[MainActivityUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java)
***
### **Test case ID: TC#10**

**Test case name**: Post answer to question online

**Preconditions**:  
1. Must be able to connect to server  
2. Question must exist

**Flow**:

|Step|User|
|---|---|
2|MainActivity Screen: Select Question
3|ViewQuestion Screen: Create Answer
4|Type in answer details:
||*Text Body = "The answer is 42!"
||*Author = "Jim"
5|ViewQuestion Screen: View new answer in list of answers under selected question.
**Postconditions**:  
1. It must be verified that the answer has filled in all answer details.  
2. It must be verified that the question is updated in the server with the new answer.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[AnswerModelTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/AnswerModelTest.java) 
***
### **Test case ID: TC#11**

**Test case name**: Post answer to question offline

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
2|MainActivity Screen: Select Question
3|ViewQuestion Screen: Create Answer
4|Type in answer details:
||*Text Body = "The answer is 42!"
||*Author = "Jim"
5|ViewQuestion Screen: View new answer in list of answers under selected question.
**Postconditions**:  
1. It must be verified that the answer has filled in all answer details.

**Tests Associated**:  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[AnswerModelTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/AnswerModelTest.java) 

***
### **Test case ID: TC#12**

**Test case name**: Post answer to question in UserListActivity

**Preconditions**:  
1. Question must exist  
2. Question must be in the user list

**Flow**:

|Step|User|
|---|---|
1|UserHome Screen: Select user list
2|UserListActivity Screen: Select Question
3|ViewQuestion Screen: Create Answer
4|Type in answer details:
||*Text Body = "The answer is 42!"
||*Author = "Jim"
5|ViewQuestion Screen: View new answer in list of answers under selected question.
**Postconditions**:  
1. It must be verified that the answer has filled in all answer details.

**Tests Associated**:  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[AnswerModelTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/AnswerModelTest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)

***
### **Test case ID: TC#13**

**Test case name**: Post comment to question online

**Preconditions**:  
1. Must be able to connect to server  
2. Question must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question
2|ViewQuestion Screen: Choose to create Comment
3|ViewComment Screen: Create comment
5|Type in comment details:
||*Text Body = "How can you not know?"
||*Author = "Joel"
6|View new comment in list of comments.
**Postconditions**:  
1. It must be verified that the comment has filled in all comment details.  
2. It must be verified that the question is updated in the server with the new comment.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[QuestionModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/QuestionModelTest.java)  
[CommentModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/CommentModelTest.java)  
[ViewCommentUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewCommentUITest.java)

***
### **Test case ID: TC#14**

**Test case name**: Post comment to question offline

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question
2|ViewQuestion Screen: Choose to create Comment
3|ViewComment Screen: Create comment
5|Type in comment details:
||*Text Body = "How can you not know?"
||*Author = "Joel"
6|View new comment in list of comments.
**Postconditions**:  
1. It must be verified that the comment has filled in all comment details.

**Tests Associated**:  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[QuestionModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/QuestionModelTest.java)  
[CommentModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/CommentModelTest.java)  
[ViewCommentUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewCommentUITest.java)

***
### **Test case ID: TC#15**

**Test case name**: Post comment to question in UserListActivity

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|UserListActivity Screen: Select Question
2|ViewQuestion Screen: Choose to create Comment
3|ViewComment Screen: Create comment
5|Type in comment details:
||*Text Body = "How can you not know?"
||*Author = "Joel"
6|View new comment in list of comments.
**Postconditions**:  
1. It must be verified that the comment has filled in all comment details.

**Tests Associated**:  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[QuestionModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/QuestionModelTest.java)  
[CommentModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/CommentModelTest.java)  
[ViewCommentUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewCommentUITest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)
***
### **Test case ID: TC#16**

**Test case name**: Post comment to answer online

**Preconditions**:  
1. Must be able to connect to server  
2. Question must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question
2|ViewQuestion Screen: Select Answer
3|ViewComment Screen: Create comment
5|Type in comment details:
||*Text Body = "How can you not know?"
||*Author = "Joel"
6|View new comment in list of comments.
**Postconditions**:  
1. It must be verified that the comment has filled in all comment details.  
2. It must be verified that the question and answer is updated in the server with the new comment.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[CommentModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/CommentModelTest.java)  
[AnswerModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/AnswerModelTest.java)  
[ViewCommentUIAnswerTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewCommentUIAnswerTest.java)
***
### **Test case ID: TC#17**

**Test case name**: Post comment to answer offline

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question
2|ViewQuestion Screen: Select Answer
3|ViewComment Screen: Create comment
5|Type in comment details:
||*Text Body = "How can you not know?"
||*Author = "Joel"
6|View new comment in list of comments.
**Postconditions**:  
1. It must be verified that the comment has filled in all comment details.

**Tests Associated**:  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[CommentModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/CommentModelTest.java)  
[AnswerModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/AnswerModelTest.java)  
[ViewCommentUIAnswerTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewCommentUIAnswerTest.java)

***
### **Test case ID: TC#18**

**Test case name**: Post comment to answer in UserListActivity

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|UserListActivity Screen: Select Question
2|ViewQuestion Screen: Select Answer
3|ViewComment Screen: Create comment
5|Type in comment details:
||*Text Body = "How can you not know?"
||*Author = "Joel"
6|View new comment in list of comments.
**Postconditions**:  
1. It must be verified that the comment has filled in all comment details.

**Tests Associated**:  
[PostingTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PostingTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[CommentModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/CommentModelTest.java)  
[AnswerModelTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/AnswerModelTest.java)  
[ViewCommentUIAnswerTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewCommentUIAnswerTest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)

***
### **Test case ID: TC#19**

**Test case name**: Mark as favorite

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
2|MainActivity Screen: Select Question
3|ViewQuestion Screen: Mark as favorite
5|Confirmation
**Postconditions**:  
1. It must be verified that the question is added to the user's favorite list.  
2. It must be verified that if the question already exists, an error message appears.

**Tests Associated**:  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)

***
### **Test case ID: TC#20**

**Test case name**: View question in favorite list

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|UserHome Screen: Select "Favorites"
3|UserListActivity Screen: View question

**Postconditions**:  
1. It must be verified that the question favorited is the same as the question displayed in the user's favorite list.  
2. It must be verified that the question displayed is the same as the question saved in file.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)
***

### **Test case ID: TC#21**

**Test case name**: Set username in question

**Preconditions**: 

**Flow**:

|Step|User|
|---|---|
2|MainActivity Screen: Create Question
5|Type in username:
||Author:"Joanna"

**Postconditions**:  
1. It must be verified that the username set is the same username displayed on the question.

**Tests Associated**:  
[MainActivityUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java)  
[SetAuthorNameTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/SetAuthorNameTest.java)

***

### **Test case ID: TC#22**

**Test case name**: Set username in answer

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
2|MainActivity Screen: Select Question
||Create Answer
5|Type in username:
||Author:"Joanna"

**Postconditions**:  
1. It must be verified that the username set is the same username displayed on the answer.

**Tests Associated**:  
[SetAuthorNameTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/SetAuthorNameTest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)
***

### **Test case ID: TC#23**

**Test case name**: Set username in comment

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
2|MainActivity Screen: Select Question
||Choose to create comment
||Create Comment
5|Type in username:
||Author:"Joanna"

**Postconditions**:  
1. It must be verified that the username set is the same username displayed in the comment.

**Tests Associated**:  
[SetAuthorNameTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/SetAuthorNameTest.java)  
[ViewCommentUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewCommentUITest.java)
***
### **Test case ID: TC#24**

**Test case name**: View question in post questions list

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|UserHome Screen: Select "Posted Questions"
3|UserListActivity Screen: View question

**Postconditions**:  
1. It must be verified that the question created is the same as the question displayed in the user's posted question list.  
2. It must be verified that the question displayed is the same as the question saved in file.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)
***
### **Test case ID: TC#25**

**Test case name**: View question in "to read" questions list

**Preconditions**:   
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|UserHome Screen: Select "To Read Questions"
3|UserListActivity Screen: View question

**Postconditions**:  
1. It must be verified that the question the user selected to read is the same as the question displayed in the user's "to read" question list.  
2. It must be verified that the question displayed is the same as the question saved in file.

**Tests Associated**:  
[DataManagerTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)
***
### **Test case ID: TC#26**

**Test case name**: Upvote a question

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select question
2|ViewQuestion Screen: Upvote the question

**Postconditions**:  
1. It must be verified that the score of the question has increased.  
2. It must be verified that the correct question is updated in local storage, and it must be updated in the server if the user is connected.  
3. It must be verified the score displayed is the same saved in file and server.

**Tests Associated**:  
[MainActivityUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[QuestionModelTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/QuestionModelTest.java)
***
### **Test case ID: TC#27**

**Test case name**: Upvote an Answer

**Preconditions**:  
1. Question must exist  
2. Answer must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select question
2|ViewQuestion Screen: Upvote the answer

**Postconditions**:  
1. It must be verified that the score of the question has increased.  
2. It must be verified that the correct question and answer is updated in local storage, and it must be updated in the server if the user is connected.  
3. It must be verified the score displayed is the same saved in file and server.

**Tests Associated**:  
[MainActivityUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java)  
[ViewQuestionUITest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/ViewQuestionUITest.java)  
[AnswerModelTest](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/AnswerModelTest.java)
***
### **Test case ID: TC#28**

**Test case name**: View by order of score

**Preconditions**:  
1. Question(s) must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: View question list
3|Select to sort by score.

**Postconditions**:  
1. It must be verified that the list of questions are sorted from highest number of votes to lowest number of votes.

**Tests Associated**:  
[SortTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/SortTest.java)
***
### **Test case ID: TC#29**

**Test case name**: View by order of date

**Preconditions**:  
1. Question(s) must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: View question list
3|Select to sort by date.

**Postconditions**:  
1. It must be verified that the list of questions are sorted from newest to oldest.

**Tests Associated**:  
[SortTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/SortTest.java)

***
### **Test case ID: TC#30**

**Test case name**: View by pictures

**Preconditions**:  
1. Question(s) must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: View question list
3|Select to sort by if questions have pictures attached.

**Postconditions**:  
1. It must be verified that the top most questions have picures and the questions that don't have pictures are at the end of the list.

**Tests Associated**:  
[SortTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/SortTest.java)

***
### **Test case ID: TC#31**

**Test case name**: Search by keyword

**Preconditions**:  
1. Question(s) must exist  
2. Must be connected to the server

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: View question list
2|Enter search word.

**Postconditions**:  
1. It must be verified that the list of questions displayed contains the search word in the question subject.  
2. It must be verified that if there are no questions with the search word, the MainAcivity should be blank.

**Tests Associated**:  
[SearchTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/SearchTest.java)

***
### **Test case ID: TC#32**

**Test case name**: Attach a picture to a question.

**Preconditions**: 

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: View question list
2|Create Question
3|Select picture to display

**Postconditions**: 
1. It must be verified that the picture is properly displayed in the ViewQuestion screen and is the same picure selected by the user.  
2. It must be verified that if the picture is successfully posted, the size is less than or equal to 64KB.  
3. It must be verified that the question is updated in file and in the server.

**Test Associated**:  
[PictureTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PictureTest.java)
***
### **Test case ID: TC#33**

**Test case name**: Attach a picture to a answer.

**Preconditions**:  
1. Question(s) must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question
2|ViewQuestion Scree: Create Answer
3|Select picture to display

**Postconditions**:  
1. It must be verified that the picture is properly displayed in the ViewQuestion screen and is the same picure selected by the user.  
2. It must be verified that if the picture is successfully posted, the size is less than or equal to 64KB.  
3. It must be verified that the question an answer is updated in file and in the server.

**Test Associated**:  
[PictureTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/PictureTest.java)

***
### **Test case ID: TC#34**

**Test case name**: Pull questions from server.

**Preconditions**:  
1. Must be connected to the server

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select option to sync

**Postconditions**:  
1. It must be verified that the questions in the server that were not displayed prior to syncing is now displayed in the MainActivity Screen.  
2. It must be verified that if questions saved locally were changed prior to syncing are now also updated locally.

**Test Associated**:  
[DataManagerTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[MainActivity.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java)

***
### **Test case ID: TC#35**

**Test case name**: Push questions from server.

**Preconditions**:  
1. Must be connected to the server

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select option to sync

**Postconditions**:  
1. It must be verified that the questions changed locally are now saved in the server.

**Test Associated**:  
[DataManagerTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[MainActivity.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/MainActivityUITest.java)

***
### **Test case ID: TC#36**

**Test case name**: Save question to cache.

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question

**Postconditions**:  
1. It must be verified that the question is added to the "read" list of questions.  
2. It must be verified that the question is saved locally.

**Test Associated**:  
[DataManagerTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)  
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)

***
### **Test case ID: TC#37**

**Test case name**: Save question "to read" list.

**Preconditions**:  
1. Question must exist

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question
3|Select question to read later.

**Postconditions**:  
1. It must be verified that the question is added to the "to read" list of questions.  
2. It must be verified that the question is saved locally.

**Test Associated**:   
[DataManagerTest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/DataManagerTest.java)   
[UserListsUITest.java](https://github.com/CMPUT301F14T03/lotsofcodingkitty/blob/master/cmput301t03appTEST-test/src/UserListsUITest.java)

***
### **Test case ID: TC#38**

**Test case name**: Add location to question with GPS

**Preconditions**:  


**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Create Question
3|Choose to include location
5|View question in MainActivity Screen.

**Postconditions**:  
1. It must be verified that the question got the correct location.

NOTE: This must be tested manually with a real phone, and not automcatically with an emulator.


***
### **Test case ID: TC#39**

**Test case name**: Add location to question by setting location.

**Preconditions**:  


**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Create Question
3|Choose to include location
||Set city name
5|View question in MainActivity Screen.

**Postconditions**:  
1. It must be verified that the city name entered is the same as the city name displayed.

NOTE: This must be tested manually with a real phone, and not automcatically with an emulator.

***

### **Test case ID: TC#40**

**Test case name**: Add location to question with GPS

**Preconditions**:  


**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question
2|ViewQuestion Screen: Create Answer
3|Choose to include location
5|View answer in ViewQuestion Screen.

**Postconditions**:  
1. It must be verified that the answer got the correct location.

NOTE: This must be tested manually with a real phone, and not automcatically with an emulator.

***
### **Test case ID: TC#41**

**Test case name**: Add location to question by setting location.

**Preconditions**:  


**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Select Question
2|ViewQuestion Screen: Create Answer
3|Choose to include location
||Set city name
5|View answer in ViewQuestion Screen.

**Postconditions**:  
1. It must be verified that the city name entered is the same as the city name displayed.

NOTE: This must be tested manually with a real phone, and not automcatically with an emulator.
