# Collections
##Path
/collections

##Format
Response are in **JSON** format.

#V1
##GET /collections/
* Retrieves a list of collections accessible to the user (authorization optional).
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Get-accessible-collections)
* Status: Implemented

##GET /collections/:id
* Retrieves a collection with this collection _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Get-a-single-collection)
* Status: Implemented

##GET /collections/:id/versions
* Retrieves collection history of the collection with this collection _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Get-collection-versions)
* Status: Not implemented

##GET /collections/:id/shares
* Retrieves list of shares of the collection with this collection _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Get-collection-shares)
* Status: Not implemented

##POST /collections
* Creates a new collection
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Create-a-new-collection)
* Status: Implemented

##POST /collections/:id/shares
* Creates a new collection share
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Create-a-new-share)
* Status: Not implemented

##PUT /collections/:id
* Updates an existing collection
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Update-a-collection)

##PUT /collections/:id/release
* Releases an existing collection
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Release-a-collection)
* Status: Implemented 

##PUT /collections/:id/discard
* Discards an existing collection
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Discard-a-collection)
* Status: Implemented

##DELETE /collections/:id
* Deletes an existing collection
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Delete-a-collection)
* Status: Implemented

##DELETE /collections/:id/shares/:shareid
* Deletes an existing share assigned to a collection or user
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Delete-a-collection-share)
* Status: implemented

#Future versions (optional, not implemented)

##GET /collections/:id/versions
* Retrieves collection history of the collection with this collection _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Get-collection-versions)
* Status: Not implemented

##GET /collections/:id/shares
* Retrieves list of shares of the collection with this collection _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Get-collection-shares)
* Status: Not implemented

##POST /collections/:id/shares
* Creates a new collection share
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Create-a-new-share)
* Status: Not implemented

##DELETE /collections/:id/shares/:shareid
* Deletes an existing share assigned to a collection or user
* [Method description](https://github.com/imeji-community/imeji/wiki/Collections:-Delete-a-collection-share)
* Status: Not implemented