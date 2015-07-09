##GET /collections/:id/items
* Retrieves a list of collection items accessible to the user (authorization optional).

###Parameters 
* q - Search query for collection items (see [Search Query Syntax](http://imeji.org/development/technical-specification/search/))

####Response status codes
- **200 OK** Successful GET and a list of items contains at least one item
- **404 Not Found** Collection with provided id does not exist

####Example request
*All collection items

  `curl http://<base-url-rest-api>/collections/YgzeK4cLp5LTpA_9/items`

*Items filtered by a query

  `curl http://<base-url-rest-api>/collections/YgzeK4cLp5LTpA_9/items?q=test`

####Example Response
JSON Formatted list of items, see [Retrieve list of items example](https://github.com/imeji-community/imeji/wiki/Items:-Get-accessible-items)