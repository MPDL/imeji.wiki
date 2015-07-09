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
**Full update** of an existing item completely. Metadata not provided in the json body will be removed from the item.
Only metadata where values are specified will remain after the item update.
This operation is supported for both raw and default formats.

###Parameters

* **file** (multipart/form-data) - file to be uploaded when new item is updated (optional)
* **json** - the JSON formatted item (containing collection URI, metadata or optionally, fetch/reference URL in case when **file** parameter is not provided i.e. file is not explicitly uploaded). Note that **JSON body must contain element "collectionId"** with valid collection identifier.
* **syntax** - syntax in which **json** has been formatted (raw|default) - if none or other than "raw" provided, input will be validated against default syntax


####Example request (update item file - default format)

    curl --user admin:admin -X PUT \
           -v include --form json='{<see_example_request_body_below>}' \
           --form=upload=<yourfilename-to-upload> \
           http://<base-url-rest-api>/items/DPVkdrApVu11zFeT

#####Example request body
See examples for request body for [creation of new item](https://github.com/imeji-community/imeji/wiki/Items:-Create-new-item#example-request)


##PATCH /items/:id
Updates an existing item partially
Note: Method TBD