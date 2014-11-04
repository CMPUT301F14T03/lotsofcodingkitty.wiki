# **Test Cases**

### **Test case ID: TC#1**

**Test case name**: View list of questions in the Main Activity

**Preconditions**: 
* Server must be available
* Must be connected to server

**Flow**:

|Step|User|
|---|---|
1|Open application
3|MainActivity Screen: User can view a list of questions by scrolling
**Postconditions**: 

1.It must be verified that the user can see a list of questions

2.It must be verified that the questions loaded are the same ones from the server


***


### **Test case ID: TC#2**

**Test case name**: View question from MainActivity

**Preconditions**: 
* Question must exist
* Must be able to connect to server

**Flow**:

|Step|User|
|---|---|
1|MainActivity Screen: Invoke UC1
2|Select Question
4|ViewQuestion Screen: View can see details of question
**Postconditions**: 

1.It must be verified that the question selected is the same displayed in ViewQuestion Screen.

2.It must be verified that the question selected is saved in "Saved Questions"

3.It must be verified that the question displayed is the same as the question pulled from the server.


***

### **Test case ID: TC#3**

**Test case name**: View question from UserListActivity

**Preconditions**: 
* Question must exist
* Question must have been added to the user list

**Flow**:

|Step|User|
|---|---|
1|UserHome Screen: Select list to view
2|UserListActivity Screen: Select Question
4|ViewQuestion Screen: View can see details of question
**Postconditions**: 

1.It must be verified that the question selected is the same displayed in ViewQuestion Screen.

2.It must be verified that the question selected is the same question loaded from file.


***

### **Test case ID: TC#4**

**Test case name**: View list of answer to question from MainActivity

**Preconditions**: 
* Question must exist
* Answer must exist
* Must be able to connect to server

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


***

### **Test case ID: TC#5**

**Test case name**: View list of answer to question from UserListActivity

**Preconditions**: 
* Question must exist
* Answer must exist

**Flow**:

|Step|User|
|---|---|
1|UserListActivity Screen: Select Question 
3|ViewQuestion Screen: View list of answers under question
**Postconditions**: 

1.It must be verified that the question selected is the same displayed in ViewQuestion Screen.

2.It must be verified that the list of answers displayed is the same as the list in the question object.

3.It must be verified that the question selected is the same question loaded from file.


***
### **Test case ID: TC#6**

**Test case name**: View answer count to question

**Preconditions**: 
* Question must exist
* Answer(s) must exist

**Flow**:

|Step|User|
|---|---|
2.1|ViewQuestion Screen: View answer count in question
**Postconditions**: 

1.It must be verified that the question selected is the same displayed in ViewQuestion Screen.

2.It must be verified that the list of answers displayed is the same as the list in the question object.

3.It must be verified that the answer count displayed is equal to the size of the list of answers.


***
### **Test case ID: TC#7**

**Test case name**: View list of saved questions

**Preconditions**: 
* Question must exist
* Question must have been viewed before

**Flow**:

|Step|User|
|---|---|
1|UserHome Screen: Select "Saved Questions"
3|UserListActivity Screen: View list of questions 
**Postconditions**: 

1.It must be verified that the list of questions displayed is the same list of questions loaded from file.


***
### **Test case ID: TC#8**

**Test case name**: Post question online

**Preconditions**: 
* Must be able to connect to server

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

1.It must be verified that the question has filled in all question details.
2.It must be verified that the question is saved to the server.
3.It must be verified that the question is added to posted questions list and is saved to file.


***
### **Test case ID: TC#9**

**Test case name**: Post question offline

**Preconditions**: 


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

1.It must be verified that the question has filled in all question details.
2.It must be verified that the question is added to posted questions list and is saved to file.


***
### **Test case ID: TC#10**

**Test case name**: Post answer to question online

**Preconditions**: 
* Must be able to connect to server
* Question must exist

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

1.It must be verified that the answer has filled in all answer details.
2.It must be verified that the question is updated in the server with the new answer.


***
### **Test case ID: TC#11**

**Test case name**: Post answer to question offline

**Preconditions**: 
* Question must exist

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

1.It must be verified that the answer has filled in all answer details.


***
### **Test case ID: TC#12**

**Test case name**: Post answer to question in UserListActivity

**Preconditions**: 
* Question must exist
* Question must be in the user list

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

1.It must be verified that the answer has filled in all answer details.


***
### **Test case ID: TC#13**

**Test case name**: Post comment to question online

**Preconditions**: 
* Must be able to connect to server
* Question must exist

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

1.It must be verified that the comment has filled in all comment details.
2.It must be verified that the question is updated in the server with the new comment.


***
