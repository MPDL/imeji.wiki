##DELETE /albums/:id

Deletes the album with identifier _:id_, if the album is not with status "RELEASED". It unlinks as well all items from the album.

####Response status codes
#####204 No Content
Successful deletion of the album with provided _:id_

#####404 Not found
The album with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to delete this album

#####403 Forbidden
Wrong credentials provided to delete this album

#####422 Unprocessable Entity
Album can not be deleted e.g. because it is in a released status

###Response
By successfull deletion 

       204 No Content

is delivered as response