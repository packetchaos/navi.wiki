# Purpose

The "agroup" command is used to create an Access Group which is used to restrict access to a group of assets. Grouping is the theme when trying to influence positive change in a risk based vulnerability management program.  Since Tagging is the natural way to group assets, it only makes since to add those to access groups for limiting access or keeping remediatiors in their lane.

# Command Options

## Create Access Groups by Tags or Agent Groups - `navi agroup`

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

# Limits

Currently all the options in navi for creating Access Groups use the Access Rules in Tenable.io which is limited to 1mb.  This turns out to be  about 1000 assets in most cases.

# Potential Changes

A tag option has been added to the Access Group endpoint.  Right now, if you use the "-tag" option, navi will grab the associated UUIDs from the DB and create an Access Group rule based on UUIDs.  This will eventually be changed to the "Tag" rule in Tenable.io, which will remove any limitations for the "-tag" option.  