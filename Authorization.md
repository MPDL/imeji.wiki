This pages describes the authorization of the imeji software.

- [User](#user)
- [User group](#user-group)
- [Roles](#roles)
  * [READ](#read)
  * [EDIT](#edit)
  * [ADMIN](#admin)

# User
There 3 types of users:
* `Restricted user`: can login
* `Default user`: can login and create collection
* `Sysadmin user`: can login, create collection and administrate imeji.

# User group
Users can be added to one or more user groups. Group members inherit the roles of the user group.

# Roles
A role defines what actions are granted to a user of a user group. Roles are granted for one collection vi the sharing feature (nb: the creator of a collection get automaticaly ADMIN role)

## READ
Actions:
* Read collection
* Read item of the collection

## EDIT
Actions:
* All READ actions
* Edit collection metadata
* Edit the metadata of the item of the collection
* Upload date into the collection
* Delete item of the collection

## ADMIN
Actions:
* All EDIT actions 
* Publish/Discard the collection
* Share a collection
* Discard item of the collection
* Set a DOi to the collection
* Delete Collection

