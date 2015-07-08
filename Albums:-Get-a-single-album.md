##GET /collections/:id
*Retrieves a collection with this collection id

####Response status codes
#####200 OK
Successful retrieval of the collection with provided _:id_

#####404 Not found
The collection with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to retrieve this collection

#####403 Forbidden
Wrong credentials provided to retrieve this collection (e.g. pending collection, but a user who is not creator of this collection and does not have a share for this collection tries to retrieve it)

####Example request
`curl http://<base-url>/collections/FKMxUpYdV9N2J4XG`

#####Example response body
    ##GET /collections/:id
*Retrieves a collection with this collection id

####Response status codes
#####200 OK
Successful retrieval of the collection with provided _:id_

#####404 Not found
The collection with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to retrieve this collection

#####403 Forbidden
Wrong credentials provided to retrieve this collection (e.g. pending collection, but a user who is not creator of this collection and does not have a share for this collection tries to retrieve it)

####Example request
`curl http://<base-url>/collections/FKMxUpYdV9N2J4XG`

#####Example response body

    {  
        "id":"i363cu7L22_KNqg_",
        "createdBy":{  
            "fullname":"test",
            "userId":"bdAKsjGTbpj9_GF"
        },
        "modifiedBy":{  
            "fullname":"test",
            "userId":"bdAKsjGTbpj9_GF"
        },
        "createdDate":"2015-06-23T15:40:42 +0200",
        "modifiedDate":"2015-06-23T15:40:58 +0200",
        "versionDate":"",
        "status":"PENDING",
        "version":0,
        "discardComment":"",
        "title":"test album",
        "description":"",
        "contributors":[  
            {  
                "id":"1YZ2Lfe7FthS9ULw",
                "familyName":"yao",
                "givenName":"yan",
                "completeName":"yao, yan",
                "alternativeName":"",
                "role":"",
                "identifiers":[  
                    {  
                        "type":"imeji",
                        "value":"zUj_RhwY1qcMlS48"
                    }
                ],
                "organizations":[  
                    {  
                        "id":"FcrgbsjdxreRU7SL",
                        "name":"MPDL",
                        "description":"",
                        "identifiers":[  
                            {  
                                "type":"imeji",
                                "value":"P2U7Z0oujpCou3US"
                            }
                        ],
                        "city":"München",
                        "country":"Germany"
                    }
                ]
            }
        ]
    }