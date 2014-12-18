# Collections
##Path
/collections

##Format
Response are in **JSON** format.

##GET /collections/
* Retrieves a list of collections accessible to the user (authorization optional).

####Example request
`curl http://localhost:8080/collections`

####Response
JSON Formatted list

####Response status codes
- **200** Successful GET and a list of collections contains at least one collection
- **204** Successful GET and an empty list of collections is returned

##GET /collections/:id
* Retrieves a collection with this collection id

####Example request
`curl http://localhost:8080/collections/FKMxUpYdV9N2J4XG`

####Response

      {  
    "id":"FKMxUpYdV9N2J4XG",
    "createdBy":{  
        "fullname":"Saquet, Bastien",
        "userId":"zhcQKsMR0A9SiC6x"
    },
    "modifiedBy":{  
        "fullname":"admin, admin",
        "userId":"w7ZfmmC5LQR8KJIN"
    },
    "createdDate":"2014-10-09T13:01:49 +0200",
    "modifiedDate":"2014-12-02T15:43:31 +0100",
    "versionDate":"2014-10-16T11:15:53 +0200",
    "status":"RELEASED",
    "version":1,
    "discardComment":"",
    "title":"Research Data",
    "description":"Test for research data",
    "contributors":[  
        {  
            "position":0,
            "id":"Od6MTBSdXYPWYSU1",
            "familyName":"Saquet",
            "givenName":"Bastien",
            "completeName":"Saquet, Bastien",
            "alternativeName":"",
            "role":"author",
            "identifiers":[  
                {  
                    "type":"imeji",
                    "value":"http://pubman.mpdl.mpg.de/cone/persons/resource/persons96343"
                }
            ],
            "organizations":[  
                {  
                    "position":0,
                    "id":"94zMk2OtjJAWtXIH",
                    "name":"Innovations, Max Planck Digital Library, Max Planck Society",
                    "description":"",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"escidoc:persistent1"
                        }
                    ],
                    "city":"",
                    "country":""
                },
                {  
                    "position":0,
                    "id":"U7Gclp2tILtS43tN",
                    "name":"MaibornWollf",
                    "description":"",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"MaibornWollf"
                        }
                    ],
                    "city":"",
                    "country":""
                }
            ]
        },
        {  
            "position":0,
            "id":"bV9XLcmWw4D6tfMH",
            "familyName":"Franke",
            "givenName":"Michael",
            "completeName":"Franke, Michael",
            "alternativeName":"",
            "role":"author",
            "identifiers":[  
                {  
                    "type":"imeji",
                    "value":"http://pubman.mpdl.mpg.de/cone/persons/resource/persons96314"
                }
            ],
            "organizations":[  
                {  
                    "position":0,
                    "id":"6wsiRwDxeuMX1wy",
                    "name":"Max Planck Digital Library, Max Planck Society",
                    "description":"",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"escidoc:persistent25"
                        }
                    ],
                    "city":"",
                    "country":""
                }
            ]
        },
        {  
            "position":0,
            "id":"4S34HiEj6qvvgTV1",
            "familyName":"Bulatovic",
            "givenName":"Natasa",
            "completeName":"Bulatovic, Natasa",
            "alternativeName":"",
            "role":"author",
            "identifiers":[  
                {  
                    "type":"imeji",
                    "value":"http://pubman.mpdl.mpg.de/cone/persons/resource/persons96308"
                }
            ],
            "organizations":[  
                {  
                    "position":0,
                    "id":"OSCfm3llkE3Foa4",
                    "name":"Innovations, Max Planck Digital Library, Max Planck Society",
                    "description":"",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"escidoc:persistent1"
                        }
                    ],
                    "city":"",
                    "country":""
                }
            ]
        }
    ],
    "profile":{  
        "profileId":"dhV6XK39_UPrItK5",
        "method":""
        }
    }
####Response status codes
- **200** Successful GET and a list of collections contains at least one collection
- **204** Successful GET and an empty list of collections is returned



