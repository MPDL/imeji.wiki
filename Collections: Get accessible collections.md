##GET /collections/
* Retrieves a list of collections accessible to the user (authorization optional).

####Example request
`curl http://<base-url-rest-api>/collections`

####Response
JSON Formatted list

####Response status codes
- **200 OK** Successful GET and a list of collections contains at least one collection
- **204 No Content** Successful GET and an empty list of collections is returned