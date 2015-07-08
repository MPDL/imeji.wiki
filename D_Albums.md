# Albums
##Path
/albums

##Format
Response are in **JSON** format.

#V1
##GET /albums/
* Retrieves a list of albums accessible to the user (authorization optional).
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Get-accessible-albums)


##GET /albums/:id
* Retrieves a album with this album_:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Get-a-single-album)


##POST /albums
* Creates a new album
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Create-a-new-album)


##PUT /albums/:id
* Updates an existing album
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Update-an-album)

##PUT /albums/:id/release
* Releases an existing album 
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Release-or-Discard-an-album)


##PUT /albums/:id/discard
* Discards an existing album
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Release-or-Discard-an-album)


##DELETE /albums/:id
* Deletes an existing album
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Delete-an-album)


##GET /albums/:id/members
* Retrieves all album members of album with specified _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Working-with-album-members)


##DELETE /albums/:id/members
* Removes all album members of album with specified _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Working-with-album-members)


##PUT /albums/:id/members/link
* Adds items to an album with specified _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Working-with-album-members)


##PUT /albums/:id/members/unlink
* Removes items from an album with specified _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Albums:-Working-with-album-members)

