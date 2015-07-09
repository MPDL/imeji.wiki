# Metadata profiles
##Path
/profiles

##Format
Responses are in **JSON** format.

#V1

##GET /profiles/
* Retrieves a list of metadata profiles to which user has access. 
* [Method description](https://github.com/imeji-community/imeji/wiki/Profiles:-Retrieve-accessible-profiles)


##GET /profiles/:id
* Retrieves a metadata profile with this _:id_ (optionally, if for id value "default" is specified, default profile is retrieved)
* [Method description](https://github.com/imeji-community/imeji/wiki/Profiles:-Get-single-profile)

##DELETE /profiles/:id
* Deletes a metadata profile with this _:id_ 
* [Method description](https://github.com/imeji-community/imeji/wiki/Profiles:-delete-a-Metadata-Profile)

##PUT /profiles/:id/release
* Releases a metadata profile with this _:id_ 
* [Method description](https://github.com/imeji-community/imeji/wiki/Profiles:-Release-or-discard-a-Metadata-Profile)

##PUT /profiles/:id/discard
* Discards a metadata profile with this _:id_ 
* [Method description](https://github.com/imeji-community/imeji/wiki/Profiles:-Release-or-discard-a-Metadata-Profile)

