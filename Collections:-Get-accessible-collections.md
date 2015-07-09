##GET /collections/
* Retrieves a list of collections accessible to the user (authorization optional).

###Parameters 
* q - Search query for Albums (see [Search Query Syntax](http://imeji.org/development/technical-specification/search/))

####Example request
`curl http://<base-url-rest-api>/collections`

####Example request with query
`curl http://<base-url-rest-api>/collections?q=test`


####Response
JSON Formatted list

####Response status codes
- **200 OK** Successful GET and a list of collections contains at least one collection
