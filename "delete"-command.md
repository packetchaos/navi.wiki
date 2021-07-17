## Delete an Object by an ID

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
