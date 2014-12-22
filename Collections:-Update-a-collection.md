##PUT /collections/:id
*Updates a collection with this collection id

####Response status codes
#####200 OK
Successful update of the collection with provided _:id_

#####404 Not found
The collection with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to update this collection

#####403 Forbidden
Wrong credentials provided to update this collection (e.g. pending collection, but a user who is not creator of this collection or does not have a share for this collection tries to update it)

####Example request

#####Example request body
       {  
         "id":"FKMxUpYdV9N2J4XG",
         "title":"Research Data",
         "description":"Test for research data",
         "contributors":[  
             {  
                 "position":0,
                 "id":"Od6MTBSdXYPWYSU1",
                 "familyName":"White",
                 "givenName":"John",
                 "completeName":"White, John",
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
                 ]
             }
            }



####Example response body

      {  
    "id":"FKMxUpYdV9N2J4XG",
    "createdBy":{  
        "fullname":"White, John",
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
    "version":2,
    "discardComment":"",
    "title":"Research Data",
    "description":"Test for research data",
    "contributors":[  
        {  
            "position":0,
            "id":"Od6MTBSdXYPWYSU1",
            "familyName":"White",
            "givenName":"John",
            "completeName":"White, John",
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
            "familyName":"Smith",
            "givenName":"John",
            "completeName":"Smith, John",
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
            "familyName":"White",
            "givenName":"Snow",
            "completeName":"Snow, White",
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