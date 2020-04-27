Search Query
- "query": some search query string <br>
- All search endpoints require the query parameter
- empty result if the query contains a non alpha numeric character

Pagination
- "page" and "size" are required parameters
- "size": number of results per page
- "page": page number
 
## Accounts Filters:
 
profile:
- "student"
- "instructor"
- "admin"
 - “parent”

grade:
- integer from 1 ... 13
^
gradeFilter only active if profile set to student
 
sort
- "alphaAsc" (first name ascending)
- "alphaDesc" (first name descending)
- "idAsc"
- "idDesc"
- "updateAsc"
- "updateDesc"
 
ex) /search/account/?query=Bob&profile=Instructor&sort=idAsc&page=1

"search for all instructors models that contain the word Bob. Return the results in ascending id order"

Return Body:

* count: total number of search results for given query 
* page: page number if specified. Else set to null
* results: list of serialized model JSON

## Courses Filters:
 
course:
- "tutoring" (max_cap = 1)
- "group" (max_cap <= 5)
- "class" (max_cap > 5)
 
availability:
- "open" (course still contains open spots)
- "filled" (course is filled)
 
sort:
- "dateAsc"
- "dateDesc"
- "timeAsc"
- "timeDesc"
 
ex) /search/courses/?query=Calculus&course=tutoring&availability=open&sort=idAsc&page=2

Return Body:

* count: total number of search results for given query 
* page: page number if specified. Else set to null
* results: list of serialized model JSON

## Sessions Filters:

time:
- "today": all sessions from today
- "past": all sessions before today
- "future": all sessions after today

sort:
- "timeAsc": earliest to latest
- "timeDesc": latest to earliest

ex) /search/session/?query=Calculus&time=today&sort=timeAsc&page=1

Return Body:

* count: total number of search results for given query 
* page: page number if specified. Else set to null
* results: list of serialized model JSON