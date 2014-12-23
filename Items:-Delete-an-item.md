##DELETE /items/:id

Deletes the item with identifier _:id_

####Response status codes
#####204 No Content
Successful deletion of the item with provided _:id_

#####404 Not found
The item with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to delete this item

#####403 Forbidden
Wrong credentials provided to delete this item

#####422 Unprocessable Entity
item can not be deleted e.g. because it is in a released status

###Response
By successfull deletion 

       204 No Content

is delivered as response