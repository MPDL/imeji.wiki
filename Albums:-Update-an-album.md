####Response status codes
#####200 OK
Successful update of the album with provided _:id_

#####404 Not found
The album with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to update this album

#####403 Forbidden
Wrong credentials provided to update this album (e.g. pending album, but a user who is not creator of this collection or does not have a share for this collection tries to update it)

#####400 Bad request
The body of the request is not syntactically correct, user provided false json body for the update request

#####422 Unprocessable Entity
Wrong data provided for the album e.g. user did not provide a title for the album (title is mandatory attribute) 


##PUT /albums/:id
* Updates an album with this album id
* If user does not provide any value for some metadata of the album, the system will remove these metadata (e.g. description).
* If user provides any value for some system generated metadata (see request body example below), the system will ignore these values

####Example request

     curl --user admin:admin \
           --header "Content-Type:application/json" \
           --header "Accept: application/json" \
           --request PUT \
           --data '{<see_example_request_body_below>}' \
            http://<baseurl>/albums/FKMxUpYdV9N2J4XG

#####Example request body
      {  
    "id":"YgzeK4cLp5LTpA_9",
  /* 
      Following album data in the comment are not editable, they are automatically provided by 
      the system.
  */
  /*
    "createdBy":{  
        "fullname":"imeji, admin",
        "userId":"WuExL7x5lGcyZpU"
    },
    "modifiedBy":{  
        "fullname":"imeji, admin",
        "userId":"WuExL7x5lGcyZpU"
    },
    "createdDate":"2015-07-08T17:26:36 +0200",
    "modifiedDate":"2015-07-08T17:26:36 +0200",
    "versionDate":"",
    "status":"PENDING",
    "version":0,
    "discardComment":"",
   */
    "title":"Research Data Album",
    "description":"Test for research data album",
    "contributors":[  
        {  
            "id":"in_1EhUzpdZrF_",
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
                    "id":"Yu1qAWi0ZZrx54n",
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
                }
            ]
        }
    ]
   }



####Example response body
* See [Collections: Get a single collection](https://github.com/imeji-community/imeji/wiki/Collections:-Get-a-single-collection) for an example response body 

##PATCH /collections/:id
Partially updates the collection (subset of any of the collection information) will only update this information.

#####Example request

     
####Example request

     curl --user admin:admin \
           --header "Content-Type:application/json" \
           --header "Accept: application/json" \
           --request PATCH \
           --data '{<see_example_request_body_below>}' \
            http://<baseurl>/collections/FKMxUpYdV9N2J4XG

#####Example request body (updating only title and description)

     {
       "title":"Test Title Updated",
       "description":"Test Description Updated",
     }

#####Example request body (updating only the name and the description of the first author organization)

       {
         "contributors":[  
             {  
                 "position":0,
                 "organizations":[  
                     {  
                         "name":"The updated name of the organization",
                         "description":"The updated description of the organization"
                      }
                   ]
              }
            ]
         }

####Example response body
Returns back the updated information snippet e.g. 

    
     {
       "title":"Test Title Updated",
       "description":"Test Description Updated",
     }


or 

     {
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
                         "name":"The updated name of the organization",
                         "description":"The updated description of the organization",
                         "identifiers":[  
                             {  
                                 "type":"imeji",
                                 "value":"escidoc:persistent1"
                             }
                          ]
                      }
                   ]
                 }
              }