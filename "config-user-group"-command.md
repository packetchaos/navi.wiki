## Create a group or Add/Remove a user from a group -  'config user group'

  * create         Create a new User Group
    * --name TEXT  The Name of the user group. Required
  * add         Add a user to a user group
    * --name TEXT  The Name of the group. Required
    * --user TEXT  The User Name to be added. Required
  * remove      Remove a user from a group. Requires --name and user
    * --name TEXT  The Name of the group. Required
    * --user TEXT  The User Name to be removed. Required

### usergroup examples

    navi config user group create --name Linux
    
    navi config user group add --user thor@marvel.avengers --name Linux
    
    navi config user group remove --user thor@marvel.avengers --name Linux

# Recent Changes

The command "navi usergroup" changed to "navi config user group" in navi version 8.2.1 on 4/24/2025