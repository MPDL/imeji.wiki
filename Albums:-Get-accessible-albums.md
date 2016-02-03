##GET /albums
* Retrieves a list of albums accessible to the user (authorization optional).

###Parameters 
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
- **200 OK** Successful GET and a list of albums contains at least one album

####Response example

    {  
    "query":"test",
    "totalNumberOfResults":2,
    "numberOfResults":2,
    "offset":0,
    "size":20,
    "results":[  
        {  
            "id":"T7cBAhLpMGa5j1n",
            "createdBy":{  
                "fullname":"Admin, Imejity",
                "userId":"Bsz2j5Jg5lA86BBx"
            },
            "modifiedBy":{  
                "fullname":"Admin, Imejity",
                "userId":"Bsz2j5Jg5lA86BBx"
            },
            "createdDate":"2015-11-26T21:24:52 +0100",
            "modifiedDate":"2015-11-26T21:24:52 +0100",
            "versionDate":"",
            "status":"PENDING",
            "version":0,
            "discardComment":"",
            "title":"Test Logo",
            "description":"",
            "contributors":[  
                {  
                    "id":"DparPZ6WpJipS1wM",
                    "familyName":"Admin",
                    "givenName":"Imejity",
                    "completeName":"Admin, Imejity",
                    "alternativeName":"",
                    "role":"",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"mfd3vh79t19ov6Mk"
                        }
                    ],
                    "organizations":[  
                        {  
                            "id":"K0uJjOBfPPdbYgT",
                            "name":"imeji community",
                            "description":"",
                            "identifiers":[  
                                {  
                                    "type":"imeji",
                                    "value":"ps3tGt4rWkVM4KRv"
                                }
                            ],
                            "city":"",
                            "country":""
                        }
                    ]
                }
            ]
        },
        {  
            "id":"d6SyiY0xalqG7oa4",
            "createdBy":{  
                "fullname":"Admin, Imejity",
                "userId":"Bsz2j5Jg5lA86BBx"
            },
            "modifiedBy":{  
                "fullname":"Admin, Imejity",
                "userId":"Bsz2j5Jg5lA86BBx"
            },
            "createdDate":"2016-01-29T13:54:18 +0100",
            "modifiedDate":"2016-02-03T11:42:53 +0100",
            "versionDate":"",
            "status":"PENDING",
            "version":0,
            "discardComment":"",
            "title":"Testing Album Test",
            "description":"asd",
            "contributors":[  
                {  
                    "id":"wp6p_KmCRsSrLaoo",
                    "familyName":"Admin",
                    "givenName":"Imejity",
                    "completeName":"Admin, Imejity",
                    "alternativeName":"",
                    "role":"",
                    "identifiers":[  
                        {  
                            "type":"imeji",
                            "value":"mfd3vh79t19ov6Mk"
                        }
                    ],
                    "organizations":[  
                        {  
                            "id":"imhhtThnN0HxYd49",
                            "name":"imeji community",
                            "description":"",
                            "identifiers":[  
                                {  
                                    "type":"imeji",
                                    "value":"ps3tGt4rWkVM4KRv"
                                }
                            ],
                            "city":"",
                            "country":""
                        }
                    ]
                }
            ]
        }
    ]
   }