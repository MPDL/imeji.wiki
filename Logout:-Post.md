##POST /
* Logout a user from the API: API Key is invalidated

####Response status codes
#####200 OK
Successful lgout

#####401 Unauthorized
Unsucessful logout

####Example request
`curl --user email:password --request POST <baseURL>/rest/logout`

or with API Key:

`curl --header "Authorization: Bearer key" --request POST <baseURL>/rest/logout`