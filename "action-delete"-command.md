# Purpose

The "delete" command is pretty obvious; it helps clean up mistakes or remove items from Tenable.io by deleting them.  This does not remove the item from the navi database so a 'navi update assets' will be required when removing things like assets and tags.

# Command Options

## Delete an Object by an ID - `navi action delete`

  * agroup   -->   Delete an access group by UUID
  * asset   -->    Delete an Asset by Asset UUID
  * bytag   -->    Delete assets by Tag. Supply Tag-string: Category:value EX: OS:Linux
  * category  -->  Delete Tag Category by Category UUID
  * container -->  Delete a container by '/repository/image/tag'
  * policy  -->    Delete a Policy by Policy ID
  * repository --> Delete repository from Container Security
  * scan    -->    Delete a Scan by Scan ID
  * tgroup  -->    Delete a target-group by target-group ID
  * user   -->     Delete a user by User ID - Not UUID
  * usergroup -->  Delete a user group by the Group ID
  * value   -->    Delete Tag Value by Value UUID

### delete examples

    navi action delete 1234 -scan

    navi action delete 8910 -tgroup

    navi action delete 12345 -asset

    navi action delete 6789 -policy
    
    navi action delete bytag OS:linux 
 

# Recent Changes 8/17/2022

Some Delete commands were removed in 7.0.1 due to API changes.

# Recent Changes 4/24/2025

The command 'navi delete' converted to 'navi action delete' in navi 8.2.1 on 4/24/25
