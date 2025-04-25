# Purpose
Tagging is a key component of a Risk Based vulnerability management program.  Using navi you can automate tagging based on plugin information or even an existing tag. Furthermore, you can continue to add to tags to create a nested tag structure. This tagging functionality and use cases are beyond the scope of this documentation.

# Command Options

## Tag assets by Plugin Name, or Plugin ID - 'navi enrich tag'

   * --c TEXT -->         Create a Tag with this Category - Required
   * --v TEXT -->         Create a Tag with this Value - Required
   * --d TEXT -->         Create a description for your Tag - Optional (TEXT"
   * --plugin TEXT -->    Define a Tag by a plugin ID - Optional (TEXT)
   * --name TEXT -->      Define a tag by text found in a plugin Name - Optional (TEXT)
   * --group TEXT -->     Define a tag by a Agent Group Name - Optional (TEXT)
   * --output TEXT -->  Create a Tag based on the text in the output. Requires --plugin
   * --port TEXT   -->  Create a Tag based on Assets that have a port open
   * --file TEXT -->    Create a Tag based on IPs in a CSV file
   * --scantime TEXT --> Create a Tag for assets that took longer than supplied minutes
   * --cc TEXT   -->     Add a Tag to a new parent tag: Child Category
   * --cv TEXT   -->     Add a Tag to a new parent tag: Child Value
   * --scanid TEXT -->  Create a tag based on a scan ID
   * --query TEXT --> Use a custom query to create a tag
                   

# Examples

    navi enrich tag --c "My Category" --v "My Value" --d "My description" --plugin 93561
    
    navi enrich tag --c "Application Vulns" --v "Java vulns" --name java
    
    navi enrich tag --c "Agent Group" --v "Linux Agents" --group "Linux"

    navi enrich tag --c "Corp Agents" --v "Agent Groups" --cc "Agent Group" --cv "Linux Agents"
    
    navi enrich tag --c "Business Unit A" --v "Daily Scan - Prod" --scanid 1234

    navi enrich tag --c "My custom" --v "Query Tag" --query "select uuid from assets where aes >= 700;"


### Query Example

Use Case: Tag all assets with a Critical Vulnerability - "Severity Tags: Critical"

    navi enrich tag --c "Severity Tags" --v "Critical" --query "select asset_uuid from vulns where severity='critical';"

Use Case: Tag a single asset

    navi enrich tag --c "Ownership" --v "Joe's Asset" --manual "c1ddce93-82d0-4a9c-a968-08c41ad99edd"
 
### Note on Pipe command
The pipe command is limited to 2000 uuids and in versions after 6.5.22 is replaced by the '--query' command.

    navi enrich tag --c "Severity" --v "Critical" --query "select asset_uuid from vulns where severity='critical';"

### Note on Tagging assets
If you created a new Tag you will need to run an update on the assets to download the new Tag relationships.
This is especially important if you want to export using your newly created tag.  Give Tenable.io 90 seconds to process the tag before updating the database.

    navi config update assets

### Note on Tagging
There were a few limitations to tagging in releases prior to 6.4.14.  All known tagging limitations have been removed
