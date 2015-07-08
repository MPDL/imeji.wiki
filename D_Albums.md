# Albums
##Path
/albums

##Format
Response are in **JSON** format.

#V1
##GET /albums/
* Retrieves a list of albums accessible to the user (authorization optional).
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Get-accessible-albums)
* Status: Implemented

##GET /albums/:id
* Retrieves a album with this album_:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Get-a-single-album)
* Status: Implemented

##GET /albums/:id/items
* Retrieves all items within the album with this album  _:id_ 
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Get-a-single-album)
* Status: Implemented

##POST /albums
* Creates a new album
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Create-a-new-album)
* Status: Implemented

##PUT /albums/:id
* Updates an existing album
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Update-an-album)

##PUT /albums/:id/release
* Releases an existing album 
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Release-an-album)
* Status: Implemented 

##PUT /albums/:id/discard
* Discards an existing album
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Discard-an-album)
* Status: Implemented

##DELETE /albums/:id
* Deletes an existing album
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Delete-an-album)
* Status: Implemented

##GET /albums/:id/members
* Retrieves all album members of album with specified _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Working-with-album-members)
* Status: Implemented

##DELETE /albums/:id/members
* Removes all album members of album with specified _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Working-with-album-members)
* Status: Implemented

##PUT /albums/:id/members/link
* Adds items to an album with specified _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Working-with-album-members)
* Status: Implemented

##PUT /albums/:id/members/unlink
* Removes items from an album with specified _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Working-with-album-members)
* Status: Implemented
