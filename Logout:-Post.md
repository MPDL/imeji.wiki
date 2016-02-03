##POST /logout
* Logout a user from the API: API Key is invalidated

###Note (current implementation)
Calling logout method invalidates the APIKey of the user. If other clients have been using the same APIKey during authentication, they will have to login the user again in order to get the APIKey which is valid at the moment (imeji will generate a new API Key if already valid API Key does not exist).

####Response status codes
#####200 OK
Successful logout 

#####401 Unauthorized
Unsucessful logout

####Example request
`curl --user email:password --request POST <baseURL>/rest/logout`

or with API Key:

`curl --header "Authorization: Bearer key" --request POST <baseURL>/rest/logout`