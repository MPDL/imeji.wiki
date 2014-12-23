##GET /items/
* Retrieves a list of items accessible to the user (authorization optional).

####Example request
`curl http://<base-url-rest-api>/items`

####Response
JSON Formatted list of items

####Response status codes
- **200 OK** Successful GET and a list of items contains at least one item
- **204 No content** Successful GET and an empty list of items is returned