JDeodorant was used to get the following refactoring suggestions. The "Status" column indicates whether the suggestion was accepted or reject. All rejected suggestions provide a reason to why it was rejected.


### Feature Envy  
|RFID#|Type|Method Name|Source Entity|Target Entity|Status|
|----|----|----|----|----|---|
|RF#1|Move Method|getCity|PostController|GeoLocationTracker|Accepted| 

### God Class  
|RFID#|Source Class|Re-factored Class|Status|
|----|----|----|----|
|RF#2|Answer|N/A|Rejected. Calls for extraction of addComment() method, the Answer object uses to add Comment objects to its Comment list; calls for extraction of upRating() method, which the Answer object uses to increment its Rating attribute.|

