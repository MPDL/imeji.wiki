##GET /profiles/:id
*Retrieves a profile with this id

####Response status codes
#####200 OK
Successful retrieval of the profilewith provided _:id_

#####404 Not found
The profile with provided _:id_ is not found (does not exist)

#####401 Unauthorized
Authentication is necessary to retrieve this profile

#####403 Forbidden
Wrong credentials provided to retrieve this profile(e.g. pending profile, but a user who is not creator of this profile tries to retrieve it)

####Example request
`curl http://<base-url>/profiles/FKMxUpYdV9N2J4XG`

#####Example response body
