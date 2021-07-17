## Create Access Groups by Tags or Agent Groups - 'agroup'
Grouping is the theme when trying to influence positive change in a risk
based vulnerability management program.  Since Tagging is the natural
way to group assets, it only makes since to add those to access groups for
limiting access or keeping remediatiors in their lane.

   * --name TEXT   -->    Create an Access group with the following Name
   * -tag       -->       Create a Access Group by a Tag
   * --c TEXT     -->     Category name to use: requires --v and Value Name
   * --v TEXT    -->      Tag Value to use; requires --c and Category Name
   * --group TEXT   -->   Create a Access Group based on a Agent Group
   * --user TEXT   -->    User you want to Assign to the Access Group
   * --usergroup TEXT --> User Group you want to assign to the Access Group
   * -scan        -->     Set Scan ONLY permission
   * -view       -->      Set View ONLY permission
   * -scanview    -->     Set Scan AND View permissions

### agroup examples

    navi agroup --name "My New Group" -tag --c "OS" --v "Linux" --user username@yourdomain -scanview
    
    navi agroup --name "My Other Group" --group "Linux" --usergroup "Linux Admins" -scan