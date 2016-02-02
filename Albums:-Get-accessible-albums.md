##GET /albums
* Retrieves a list of albums accessible to the user (authorization optional).

###Parameters 
* q - Search query for Albums (see [Search Query Syntax](http://imeji.org/development/technical-specification/search/))
* **q** - Search query for Albums(see [Search Query Syntax](http://imeji.org/development/technical-specification/search/))
* **offset** - display next "_value-of-offset-parameter_" albums in the search result
* **size** - size of the list (20 is default)


####Example request to retrieve all Albums
`curl http://<base-url-rest-api>/albums`

####Example request to retrieve Albums filtered by query
`curl http://<base-url-rest-api>/albums?q=test`

####Response
JSON Formatted list of Albums

####Response status codes
- **200 OK** Successful GET and a list of collections contains at least one collection

####Response example

    [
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
    },
    {
        "id":"d5iRsbi8TC6vHEGo",
        "createdBy":{
            "fullname":"test",
            "userId":"bdAKsjGTbpj9_GF"
        },
        "modifiedBy":{
            "fullname":"test",
            "userId":"bdAKsjGTbpj9_GF"
        },
        "createdDate":"2015-06-23T11:50:07 +0200",
        "modifiedDate":"2015-06-23T11:54:22 +0200",
        "versionDate":"2015-06-23T11:51:43 +0200",
        "status":"RELEASED",
        "version":1,
        "discardComment":"",
        "title":"164 album",
        "description":"",
        "contributors":[
            {
                "id":"lnBOUAeG_mjJzTX",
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
                        "id":"Ej2X2kXUPeBBSdqD",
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
    ]