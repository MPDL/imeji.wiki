# Items
##Path
/items

##Format
Responses are in **JSON** format.

##GET /items/
* Retrieves a list of items created by the user or shared explicitly with the user. 
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Get-accessible-items)
* Note: TBD further


##GET /items/:id
* Retrieves an item with this _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Get-single-item)
* Status: Implemented in v1

##GET /items/:id/versions
* Retrieves history of the item with this item _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Get-item-versions)

##GET /items/:id/shares
* Retrieves list of shares of the item with this item _:id_
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Get-item-shares)

##POST /items
* Creates a new item
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Create-new-item)
* Status: Implemented in v1 (metadata not supported)

##POST /items/:id/shares
* Creates a new item share
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Create-a-new-share)

##PUT /items/:id
* Updates an existing item
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Update-an-item)

##DELETE /items/:id
* Deletes an existing item
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Delete-an-item)

##DELETE /items/:id/shares/:shareid
* Deletes an existing item share
* [Method description](https://github.com/imeji-community/imeji/wiki/Items:-Delete-an-item-share)