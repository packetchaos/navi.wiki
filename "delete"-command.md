# Purpose

The "delete" command is pretty obvious; it helps clean up mistakes or remove items from Tenable.io by deleting them.  This does not remove the item from the navi database so a 'navi update assets' will be required when removing things like assets and tags.

# Command Options

## Delete an Object by an ID - `navi delete`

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

    navi delete 1234 -scan

    navi delete 4567 -agroup

    navi delete 8910 -tgroup

    navi delete 12345 -asset

    navi delete 6789 -policy
    
    navi delete bytag OS:linux 

## Note: 

Assets that are deleted are not removed from the Tenable.io license per the Tenable.io licensing agreement.  Use the "navi network change" command to reduce the "Asset age-out" of a network to remove assets automatically from your license.  
