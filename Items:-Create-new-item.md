##POST /items
Creates a new imeji item in a collection (multipart/form-data)

###Parameters 
* **file** (multipart/form-data) - file to be uploaded when new item is created (optional)
* **json** - the JSON formatted item (containing collection URI, metadata or optionally, fetch/reference URL in case when **file** parameter is not provided i.e. file is not explicitly uploaded). Note that **JSON body must contain element "collectionId"** with valid collection identifier.
* **syntax** - syntax in which **json** has been formatted (raw|default) - if none or other than "raw" provided, input will be validated against default syntax


####Response status codes
#####201 Created
Successful creation of the item

#####400 Bad request
The body of the request is not syntactically correct, user provided false body for the request 

#####401 Unauthorized
Authentication is necessary to create an item, and user is not authenticated or provided invalid credentials 

#####403 Forbidden
Wrong credentials provided to create an item (User does not have a right to create it)

#####422 Unprocessable Entity
The body of the request is syntactically correct, but data are not semantically correct e.g. missing a mandatory field such as the collectionid.

####Example request

    curl --user admin:admin \
           -v include --form json='{<see_example_request_body_below>}' \
           --form=upload=<yourfilename-to-upload> \
           http://<base-url-rest-api>/items

#####Example request body
#######JSON body of request with directly uploaded file, file name is not provided explicitly
    {
          "collectionId": "WI2WwImATeSje4VG",
          "metadata": {"tags":"mytags", "title":"some Title"}
      }

#######JSON body of the request with directly uploaded file, but change the filename during item creation 

       {
          "collectionId": "WI2WwImATeSje4VG",
          "filename": "imeji_resource_history_resttest_changed_filename.png",
          "metadata": {"tags":"mytags", "title":"some Title"}
        }

#######JSON body of the request containing the URL from where the file should be fetched
       {
          "collectionId": "WI2WwImATeSje4VG",
          "fetchUrl" : "http://somefetchurl/thisistheoriginalfilename.png"
          "filename": "imeji_resource_history_resttest_changed_filename.png",
           "metadata": {"tags":"mytags", "title":"some Title"}
        }

In the examples above, the file fetched will be renamed to the provided new _**filename**_. If the _**filename**_ parameter was ommitted, the _**original file name**_ is stored with the uploaded file (as fetched from the provided _**fetchUrl**_)

#######Request containing the URL from where the file should be referenced 
       {
          "collectionId": "WI2WwImATeSje4VG",
          "referenceUrl" : "http://somefetchurl/thisistheoriginalfilename.png"
           "metadata": {"tags":"mytags", "title":"some Title"}
        }

An item will be created in Imeji, but the file content will not be uploaded to internal imeji storage, rather will be referenced. This method can be used to reference already existing file storage and describe the files through imeji. 

#####Response
* See also [Get single item](https://github.com/imeji-community/imeji/wiki/Items:-Get-single-item) for example response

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
        "tags":"mytags",
        "title":"some Title",
     }
     }