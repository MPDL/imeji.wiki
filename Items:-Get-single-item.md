##GET /items/:id
*Retrieves an item this item _:id_

###Parameters
* **syntax**- (raw|default) - Desired format of the result (if anything different than "raw" is specified, default syntax will be used)

####Response status codes
#####200 OK
Successful retrieval of the item with provided _:id_

#####404 Not found
The item with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to retrieve this item

#####403 Forbidden
Wrong credentials provided to retrieve this item (e.g. pending item, but a user who is not a creator and does not have a share tries to retrieve it)

####Example request (default syntax)
`curl http://<base-url-rest-api>/e23kOHO8GwHogh1v`

######Example response body 
    
    {  
    "id":"MzNF1E5iJogKnG99",
    "createdBy":{  
        "fullname":"Shi, Allen",
        "userId":"VVP5wGtYQMzvQUQ3"
    },
    "modifiedBy":{  
        "fullname":"Shi, Allen",
        "userId":"VVP5wGtYQMzvQUQ3"
    },
    "createdDate":"2015-06-23T11:16:04 +0200",
    "modifiedDate":"2015-06-23T11:16:04 +0200",
    "versionDate":"",
    "status":"RELEASED",
    "version":0,
    "discardComment":"",
    "visibility":"PUBLIC",
    "collectionId":"DCQVKA8esikfRTWi",
    "filename":"20150623_111553.wav",
    "mimetype":"audio/x-wav",
    "checksumMd5":"0d67ea9c14806b2b0dc0fadd0ec831f3",
    "webResolutionUrlUrl":"https://dev-faces.mpdl.mpg.de/file/DCQVKA8esikfRTWi/91/0e/f6/38-d071-42d9-a100-ee933c93393b/0/web/eb35833b12507d068708b71d4ec66b40.jpg",
    "thumbnailUrl":"https://dev-faces.mpdl.mpg.de/file/DCQVKA8esikfRTWi/91/0e/f6/38-d071-42d9-a100-ee933c93393b/0/thumbnail/eb35833b12507d068708b71d4ec66b40.jpg",
    "fileUrl":"https://dev-faces.mpdl.mpg.de/file/DCQVKA8esikfRTWi/91/0e/f6/38-d071-42d9-a100-ee933c93393b/0/original/eb35833b12507d068708b71d4ec66b40.wav",
    "fileSize":132652,
    "metadata":{  
        "tags":"test",
        "author":"Allen",
        "title":"Amalienstraße 33-37, 80799 München, Germany",
        "location":{  
            "name":"Amalienstraße 33-37, 80799 München, Germany",
            "longitude":11.5768219,
            "latitude":48.1480312
        },
        "deviceID":"1",
        "accuracy":21.21299934387207
    }
    }

####Example request (raw syntax)
`curl http://<base-url-rest-api>/e23kOHO8GwHogh1v?syntax=raw`

#####Example response body (raw syntax)
       {
        "id": "PiX9p5cB16aPiLkY",
        "createdBy": {
         "fullname": "Saquet, Bastien",
          "userId": "zhcQKsMR0A9SiC6x"
          },
          "modifiedBy": {
            "fullname": "admin, admin",
            "userId": "w7ZfmmC5LQR8KJIN"
          },
          "createdDate": "2014-07-25T13:51:37 +0200",
          "modifiedDate": "2014-12-23T11:55:14 +0100",
          "versionDate": "",
          "status": "PENDING",
          "version": 0,
          "discardComment": "",
          "visibility": "PRIVATE",
          "collectionId": "WI2WwImATeSje4VG",
          "filename": "imeji_resource_history.png",
          "mimetype": "application/octet-stream",
          "checksumMd5": "2e13b5bbdeefd4875227d69393e06c52",
          "webResolutionUrlUrl": "http://dev-faces.mpdl.mpg.de/imeji/file/WI2WwImATeSje4VG/f8/9e/f5/fc-2b8a-4a4d-       a7b6-36f463e545f8/0/web/ec5af32f8360cc98c2c551fa8f289896.jpg",
          "thumbnailUrl": "http://dev-faces.mpdl.mpg.de/imeji/file/WI2WwImATeSje4VG/f8/9e/f5/fc-2b8a-4a4d-a7b6-        36f463e545f8/0/thumbnail/ec5af32f8360cc98c2c551fa8f289896.jpg",
          "fileUrl": "http://dev-faces.mpdl.mpg.de/imeji/file/WI2WwImATeSje4VG/f8/9e/f5/fc-2b8a-4a4d-a7b6-36f463e545f8/0/original/ec5af32f8360cc98c2c551fa8f289896.png",
          "metadata": [
            {
              "position": 0,
              "value": {
                "text": "TEST DATA SET"
              },
              "statementUri": "http://imeji.org/terms/statement/YdQbalnDR2sqQQp",
              "typeUri": "http://imeji.org/terms/metadata#text",
              "labels": [
                {
                  "language": "en",
                  "value": "DATA_SET_PARAMETER_NAME"
                }
              ]
            },
            {
              "position": 1,
              "value": {
                "text": "This is a test data set"
              },
              "statementUri": "http://imeji.org/terms/statement/X4K2c_8ZSB9Hn2Fu",
              "typeUri": "http://imeji.org/terms/metadata#text",
              "labels": [
                {
                  "language": "en",
                  "value": "Description"
                }
              ]
            },
            {
              "position": 2,
              "value": {
                "person": {
                  "position": 0,
                  "id": "PolmW4pE2hhfg2Fm",
                  "familyName": "Smith",
                  "givenName": "Adam",
                  "completeName": "Smith, Adam",
                  "alternativeName": "Smith, A.",
                  "role": "author",
                  "identifiers": [
                    {
                      "type": "imeji",
                      "value": ""
                    }
                  ],
                  "organizations": [
                    {
                      "position": 0,
                      "id": "pyYhNhKZLAMm8_lW",
                      "name": "",
                      "description": "",
                      "identifiers": [
                        {
                          "type": "imeji",
                          "value": ""
                        }
                      ],
                      "city": "",
                      "country": ""
                    }
                  ]
                }
              },
              "statementUri": "http://imeji.org/terms/statement/QUdqCqbsI97T2FW6",
              "typeUri": "http://imeji.org/terms/metadata#conePerson",
              "labels": [
                {
                  "language": "en",
                  "value": "Author"
                }
              ]
            },
            {
              "position": 3,
              "value": {
                "date": "2014-12-25"
              },
              "statementUri": "http://imeji.org/terms/statement/xswPwWKgoWu8WyLn",
              "typeUri": "http://imeji.org/terms/metadata#date",
              "labels": [
                {
                  "language": "en",
                  "value": "Date of creation"
                    }
                  ]
                }
              ]
            }