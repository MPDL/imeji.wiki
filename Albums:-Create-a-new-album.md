##POST /albums
Creates a new imeji album

####Response status codes
#####201 Created
Successful creation of the album

#####400 Bad request
The body of the request is not syntactically correct, user provided false body for the request 

#####401 Unauthorized
Authentication is necessary to create an album, and user is not authenticated or provided invalid credentials 

#####403 Forbidden
Wrong credentials provided to create an album (User does not have a right to create an album)

#####422  Unprocessable Entity
The body of the request is syntactically correct, but data are not semantically correct e.g. missing a mandatory field such as the title of the album.


####Example request

    curl --user admin:admin \
           --header "Content-Type:application/json" \
           --header "Accept: application/json" \
           --request POST \
           --data '{<see_example_request_body_below>}' \
           http://<baseurl>/albums

#####Example request body
      {  
        "title":"Research Data Album",
        "description":"Test for research data album",
      "contributors":[  
        {  
            "familyName":"White",
            "givenName":"John",
            "completeName":"White, John",
            "alternativeName":"Lucky Tester",
            "role":"author",
            "identifiers":[  
                {  
                    "type":"imeji",
                    "value":"http://pubman.mpdl.mpg.de/cone/persons/resource/persons96343"
                }
            ],
            "organizations":[  
                {  
                    "id":"94zMk2OtjJAWtXIH",
                    "name":"Innovations, Max Planck Digital Library, Max Planck Society",
                    "description":"",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"someveryspecificIdentifier"
                        }
                    ],
                    "city":"München",
                    "country":"Deutschland"
                },
                {  
                    "name":"Testing organization",
                    "description":"There is no description for the Testing organization",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"veryspecific"
                        }
                    ],
                    "city":"Some great city",
                    "country":"Some nice country"
                }
            ]
        },
        {  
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
                    "id": "yoKdu0PjrJKWLXRN",                   
                    "name":"Max Planck Digital Library, Max Planck Society",
                    "description":"",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"nicePersistentId"
                        }
                    ],
                    "city":"",
                    "country":""
                }
            ]
        }
     ]
    }

#####Response
* See [Albums: Get a single album](https://github.com/imeji-community/imeji/wiki/Albums:-Get-a-single-album) for example response
