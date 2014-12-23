##DELETE /items/:id/shares/:shareid
Deletes a share with identifier _:shareid_ in the item with identifier _:id_

####Response status codes
#####204 No Content
Successful deletion of the item share with provided _:shareid_

#####404 Not found
The share with provided _:shareid_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to delete this item share

#####403 Forbidden
Wrong credentials provided to delete this item share

###Response
By successfull deletion 

       204 No Content

is delivered as response