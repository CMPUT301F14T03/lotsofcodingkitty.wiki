JDeodorant was used to get the following refactoring suggestions. The "Status" column indicates whether the suggestion was accepted or reject. All rejected suggestions provide a reason to why it was rejected.


### Feature Envy  
|RFID#|Type|Method Name|Source Class|Target Class|Status|
|----|----|----|----|----|---|
|1|Move Method|getCity()|PostController|GeoLocationTracker|Accepted| 


### God Class  
|RFID#|Type|Method Name|Source Class|Target Class|Status|
|----|----|----|----|----|----|
|2|Extract Class|upRating()|Answer|N/A|Rejected. Answer model calls upRating() method in order to increment its Rating attribute.|
|3|Extract Class|addComment(Comment)|Answer|N/A|Rejected.  Answer model calls addComment(Comment) method in order to add a Comment object to the Answer model's ArrayList<Comment> attribute, which keeps track of which Comment object belongs to the Answer object.|


### Type Checking
|RFID#|Type|Method Name|Source Class|Target Class|Status|
|----|----|----|----|----|----|
|4|Replace Type Code with State/Strategy|sortQuestions(int)|PostController|PostController|Accepted|
