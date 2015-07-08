##GET /albums/:id/members
* Retrieves a list of album members (items) accessible to the user (authorization optional).

####Response status codes
- **200 OK** Successful GET and a list of items contains at least one item
- **404 Not Found** Album with provided id does not exist

####Example request
*All members

  `curl http://<base-url-rest-api>/albums/YgzeK4cLp5LTpA_9/members`

*Members filtered by a query

  `curl http://<base-url-rest-api>/albums/YgzeK4cLp5LTpA_9/members?q=test`

####Example Response
JSON Formatted list of items, see [Retrieve list of items example](https://github.com/imeji-community/imeji/wiki/Items:-Get-accessible-items)

