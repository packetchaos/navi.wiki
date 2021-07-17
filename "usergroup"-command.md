## Create a group or Add/Remove a user from a group -  'usergroup'

  * create         Create a new User Group
    * --name TEXT  The Name of the user group. Required
  * add         Add a user to a user group
    * --name TEXT  The Name of the group. Required
    * --user TEXT  The User Name to be added. Required
  * remove      Remove a user from a group. Requires --name and user
    * --name TEXT  The Name of the group. Required
    * --user TEXT  The User Name to be removed. Required

### usergroup examples

    navi usergroup create --name Linux
    
    navi usergroup add --user thor@marvel.avengers --name Linux
    
    navi usergroup remove --user thor@marvel.avengers --name Linux