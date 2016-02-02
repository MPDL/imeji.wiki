##POST /
* Login a user to the API

####Response status codes
#####200 OK
Successful login

#####401 Unauthorized
Unsucessful login: Check login/password or API Key

####Example request
`curl --user email:password --request POST <baseURL>/rest/login`

#####Example response body
     {
        "email":"saquet@mpdl.mpg.de",
        "quota":26843545600,
         "apiKey":"eyJraWQiOm51bGwsImFsZyI6IlJTMjU2In0.eyJleHAiOjEzMDMwMjE0NTI4NiwianRpIjoiZnNXX1RPdHJEbWppR2RGal9GWUw5USIsImlhdCI6MTQ1MzEyNjQwNiwic3ViIjoiaHR0cDovL2Rldi1mYWNlcy5tcGRsLm1wZy5kZS9pbWVqaS91c2VyLzlXRHZlSWJVVHdEZm1YNEMifQ.UavPmcd2Hl0XqLXWooWqBaJqeqWY9IT0a8yJJPrGsIEMM46wnAoj0roejjgTKs58hWfcCOkBTNkKBGI-GtC0GBpr9v5S4i1uh8sl33HxdT-JNKcZyAHWuBLLJuKvRF-hAh4CsumN1-8trz4sr-_zrXIwdHpqoSXj7YwsJToWjpPir045hID2s9pLd82Lbi2-YuA1M3hCdIToH7hdVeWVFfTXWADAdn9PT3rteyGEst70QMWiPURwdeoqoGuCFAOY7yk1a9pAxEwmIu2ZkwonEiCaWUqqv-Wnoxx7DRTl9FImfa6ulagMe_9KC3XGYWcieu6GNZQEMK4IyCzIEYtcfA",
        "person":{
            "id":"_JNhzjKkLQNtZ9M2",
            "familyName":"Saquet",
            "givenName":"Bastien",
            "completeName":"Saquet, Bastien",
            "alternativeName":"",
            "role":"",
            "identifiers":[
                {
                     "type":"imeji",
                    "value":"_JNhzjKkLQNtZ9M2"
                }
            ],
            "organizations":[
                {
                    "id":"u93RAFKLMV0BCoX",
                    "name":"Max Planck Digital Library",
                    "description":"",
                    "identifiers":[
                    {
                        "type":"imeji",
                        "value":"u93RAFKLMV0BCoX"
                    }
                ],
                "city":"Munich",
                "country":"Germany"
                }
            ]
        }
    }