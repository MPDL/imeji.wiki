##PUT /collections/:id/release
* Releases a collection with this collection id

####Response status codes
#####200 OK
Successful release of the collection with provided _:id_

#####404 Not found
The collection with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to release this collection

#####403 Forbidden
Wrong credentials provided to release this collection

#####422 Unprocessable Entity
Collection can not be released due to validation errors such as: collection has been already released or withdrawn;

####Example request

`       curl --user admin:admin \`
           `--request PUT \`
           `https://<baseurl>/collections/FKMxUpYdV9N2J4XG/release`
      

####Example response
   By successful release, this method should return 200 OK as response code + JSON representation of the released collection  (for successful releases only).

   See [Collections: Get a single collection example](https://github.com/imeji-community/imeji/wiki/Collections:-Get-a-single-collection)


