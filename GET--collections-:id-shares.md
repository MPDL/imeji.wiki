##GET /collections/:id/shares
*Retrieves information about the shares of the collection with provided _:id_

####Response status codes
#####200 OK
Successful retrieval of the collection shares with provided _:id_

#####404 Not found
The collection with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to retrieve the collection shares

#####403 Forbidden
Wrong credentials provided to retrieve this collection shares (e.g. pending collection, but a user who is not creator of this collection and does not have a share for this collection tries to retrieve it)

####Example request
    curl http://localhost:8080/collections/FKMxUpYdV9N2J4XG/shares

####Example response
      {  
       "id":"FKMxUpYdV9N2J4XG",
       "title":"Research Data",
       "description":"Test for research data",
       "shares":[  
        {  
            "share":"FKMxUpYdV9N2J4XG11",
            "action":"READ",
            "createdBy":{  
               "fullname":"White, John",
               "userId":"zhcQKsMR0A9SiC6x"
            },
            "assignedTo":{  
               "fullname":"Black, John",
               "userId":"zhcQKsMR0A9SiC6x"
            }
        },
        {  
            "share":"FKMxUpYdV9N2J4XG12",
            "action":"READ",
            "createdBy":{  
               "fullname":"White, John",
               "userId":"zhcQKsMR0A9SiC6x"
            },
            "assignedTo":{  
               "fullname":"Red, John",
               "userId":"zhcQKsMR0A9SiC8x"
            }
        },
      ]
    }