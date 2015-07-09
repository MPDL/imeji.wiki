* [Full item update](https://github.com/imeji-community/imeji/wiki/Items:-Update-an-item#put-items)
* [Partial item update](https://github.com/imeji-community/imeji/wiki/Items:-Update-an-item#patch-itemsid)

####Response status codes
#####200 OK
Successful update of the item with provided _:id_

#####404 Not found
The item with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to update this item

#####403 Forbidden
Wrong credentials provided to update this item 

#####400 Bad request
The body of the request is not syntactically correct, user provided false json body for the update request

#####422 Unprocessable Entity
Wrong data provided for the item e.g. badly formatted file name

##PUT /items/:id
Updates an existing item

###Parameters


_**Implementation note v1:**_  No metadata can be updated through the provided method. Only file can be updated.


####Example request

    curl --user admin:admin -X PUT \
           -v include --form json='{<see_example_request_body_below>}' \
           --form=upload=<yourfilename-to-upload> \
           http://<base-url-rest-api>/items/DPVkdrApVu11zFeT

#####Example request body
#######Request with directly uploaded file (to replace the old file)
File name is not provided explicitly
       {
          "collectionId": "WI2WwImATeSje4VG",
          "metadata": []
        }

#######Request with directly uploaded file, but change the filename during file update
       {
          "collectionId": "WI2WwImATeSje4VG",
          "filename": "imeji_resource_history_resttest_changed_filename.png",
          "metadata": []
        }

#######Request containing the URL from where the new file should be fetched during the item update
       {
          "collectionId": "WI2WwImATeSje4VG",
          "fetchUrl" : "http://somefetchurl/thisistheoriginalfilename.png"
          "filename": "imeji_resource_history_resttest_changed_filename.png",
          "metadata": []
        }

In the example above, the file fetched will be renamed to the provided new _**filename**_. If the _**filename**_ parameter was ommitted, the _**original file name**_ is stored with the uploaded file (as fetched from the provided _**fetchUrl**_)

#######Request containing the URL from where the file should be referenced
       {
          "collectionId": "WI2WwImATeSje4VG",
          "referenceUrl" : "http://somefetchurl/thisistheoriginalfilename.png"
          "metadata": []
        }

An item will be updated in Imeji, but the file content will not be uploaded to internal imeji storage, rather will be referenced. If there was local content in imeji storage before, it will be removed. 

#####Response
* See also [Get single item](https://github.com/imeji-community/imeji/wiki/Items:-Get-single-item) for example response

        {
          "id": "DPVkdrApVu11zFeT",
          "createdBy": {
            "fullname": "admin, admin",
            "userId": "w7ZfmmC5LQR8KJIN"
          },
          "modifiedBy": {
            "fullname": "admin, admin",
            "userId": "w7ZfmmC5LQR8KJIN"
          },
          "createdDate": "2014-12-23T13:25:58 +0100",
          "modifiedDate": "2014-12-23T13:25:58 +0100",
          "versionDate": "",
          "status": "PENDING",
          "version": 0,
          "visibility": "PRIVATE",
          "collectionId": "WI2WwImATeSje4VG",
          "filename": "imeji_resource_history_resttest.png.png",
          "mimetype": "image/png",
          "checksumMd5": "a9e50be677d117e2354bed272ab2197f",
          "webResolutionUrlUrl": "http://dev-faces.mpdl.mpg.de/imeji/file/WI2WwImATeSje4VG/5a/49/ae/3b-6a36-4383-8172-021dc28f6304/0/web/5243bb04ff3e4bc1ec7aa861f7f26ed7.jpg",
          "thumbnailUrl": "http://dev-faces.mpdl.mpg.de/imeji/file/WI2WwImATeSje4VG/5a/49/ae/3b-6a36-4383-8172-021dc28f6304/0/thumbnail/5243bb04ff3e4bc1ec7aa861f7f26ed7.jpg",
          "fileUrl": "http://dev-faces.mpdl.mpg.de/imeji/file/WI2WwImATeSje4VG/5a/49/ae/3b-6a36-4383-8172-021dc28f6304/0/original/5243bb04ff3e4bc1ec7aa861f7f26ed7.png",
          "metadata": []
        }


##PATCH /items/:id
Updates an existing item partially
Note: Method TBD