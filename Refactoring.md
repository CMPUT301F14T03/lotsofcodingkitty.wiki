JDeodorant was used to get the following refactoring suggestions. The "Status" column indicates whether the suggestion was accepted or reject. All rejected suggestions provide a reason to why it was rejected.
##Table Of Contents
|Bad Smell|
|------------|
[Feature Envy](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Refactoring#feature-envy)|
[God Class](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Refactoring#god-class)|
[Type Checking](https://github.com/CMPUT301F14T03/lotsofcodingkitty/wiki/Refactoring#type-checking)|
## Feature Envy  
|RFID#|Type|Method Name|Source Class|Target Class|Status|
|----|----|----|----|----|---|
|1|Move Method|getCity()|PostController|GeoLocationTracker|Accepted| 
|5|Move Method|getQuestionsFromID(...)|PostController|N/A|Rejected.  The Post Controller uses this method to load locally saved list of Question objects in order for the user to access them.|
|6|Move Method|answerAQuestionToServer(...)|PostController|PushController|Accepted|
|7|Move Method|commentAnAnswerToServer(...)|PostController|PushController|Accepted|
|8|Move Method|commentAQuestionToServer(...)|PostController|PushController|Accepted|



## God Class  
|RFID#|Type|Method Name|Source Class|Target Class|Status|
|----|----|----|----|----|----|
|2|Extract Class|upRating()|Answer|N/A|Rejected. Answer model calls upRating() method in order to increment its Rating attribute.|
|3|Extract Class|addComment(...)|Answer|N/A|Rejected.  Answer model calls addComment(...) method in order to add a Comment object to the Answer model's ArrayList<Comment> attribute, which keeps track of which Comment object belongs to the Answer object.|
|9|Extract Class|addAnswer(...)|Question|N/A|Rejected.  Question model calls addAnswer(...) method in order to add an Answer object to the Question model's ArrayList<Answer> attribute, which keeps track of which Answer object belongs to the Question object.|
|10|Extract Class|setAnswerAdapter()|ViewQuestion|N/A|Rejected.  This method is used to set this view's adapter, which contains all the XML elements used to graphically convey the attributes of the Answer object.|

## Type Checking
|RFID#|Type|Method Name|Source Class|Target Class|Status|
|----|----|----|----|----|----|
|4|Replace Type Code with State/Strategy|sortQuestions(...)|PostController|PostController|Accepted|
