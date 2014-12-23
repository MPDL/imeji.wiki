##GET /items/:id/versions
*Retrieves information about the history of the item with provided _:id_

####Response status codes
#####200 OK
Successful retrieval of the item history with provided _:id_

#####404 Not found
The item with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary for this method

#####403 Forbidden
Wrong credentials provided to retrieve this item history 

####Example request
    curl http://<base-url-rest-api>/items/FKMxUpYdV9N2J4XG/versions

####Example response
      {  
       "id":"FKMxUpYdV9N2J4XG",
       "versions":[  
        {  
            "version":1,
            "date":"2014-10-09T13:01:49 +0200",
            "comment":"Some first comment",
            "status":"PENDING",
            "createdBy":{  
               "fullname":"White, John",
               "userId":"zhcQKsMR0A9SiC6x"
            }
        },
        {  
            "version":2,
            "date":"2014-10-10T13:01:52 +0200",
            "comment":"Some second comment",
            "status":"PENDING",
            "createdBy":{  
               "fullname":"Black, John",
               "userId":"zhcQKsMR0A9SiC7x"
            }
        }
      ]
    }