# Collections
##Path
/collections

##Format
Response formats are mostly **JSON**.


##GET /collections/
* Retrieves a list of collections accessible to the user (authorization optional).

####Example request

`curl http://localhost:8080/collections`

####Response
JSON Formatted list

####Response status codes
- **200** Successful GET and a list of collections contains at least one collection
- **204** Successful GET and an empty list of collections is returned






