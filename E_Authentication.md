# Authentication
##_Explicit login_
Explicit authentication via the REST API is simple: posting (login method) the user credentials responds with newly generated API Key which is valid as long as the user is not explicitly logged-out. The newly generated API Key is invalidated by calling the logout method.

Note: [Logout Note](https://github.com/imeji-community/imeji/wiki/Logout:-Post#note)

##_Basic access authentication _
Alternatively, you may authenticate each request by posting a username and a password in the Authorization field of your request header (see [Basic access authentication (Client side)](https://en.wikipedia.org/wiki/Basic_access_authentication#Client_side))


##Path
/
##Format
Responses are in **JSON** format.

#V1
##POST /login
- Login a user to the instance
- [Method description](https://github.com/imeji-community/imeji/wiki/Login:-Post)

##POST /logout
- Logout a user from the instance: The API Key is invalidated
- [Method description](https://github.com/imeji-community/imeji/wiki/Logout:-Post)