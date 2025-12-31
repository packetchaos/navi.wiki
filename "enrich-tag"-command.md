# Purpose
Tagging is a key component of a Risk Based vulnerability management program.  Using navi you can automate tagging based on plugin information or even an existing tag. Furthermore, you can continue to add to tags to create a nested tag structure. This tagging functionality and use cases are beyond the scope of this documentation.

# Command Options

## Tag assets by Plugin Name, or Plugin ID - 'navi enrich tag'

   * --c -->               Create a Tag with the following Category name
                         [required]
   * --v -->               Create a Tag Value; requires --c and Category Name or
                          UUID  [required]
   * --d -->               Description for your Tag
   * --cve -->             Tag based on a CVE ID
   * --cpe -->             Tag based on a CPE
   * --plugin -->          Create a tag by plugin ID
   * --output -->          Create a Tag based on the text in the output.
                          Requires --plugin
   * --name -->            Create a Tag by the text found in the Plugin Name
   * --group -->           Create a Tag based on a Agent Group
   * --xrefs -->           Tag by Cross References like CISA
   * --xid, --xref-id -->  Specify a Cross Reference ID
   * --route_id -->        Tag assets by a Route ID in the vuln_route table.
   * --port -->            Create a Tag based on Assets that have a
                          vulnerability on a port.
   * --file -->            Create a Tag based on IPs in a CSV file.
   * --scantime -->        Create a Tag for assets that took longer than
                          supplied minutes
   * --scanid -->          Create a tag by Scan ID
   * --histid -->          Focus on a specific scan history; Requires --scanid
   * --query -->           Use a custom query to create a tag.
   * --manual -->          Tag assets manually by supplying the UUID
   * --missed -->          Tag Agents that missed authentication in given number
                          of days
   * --byadgroup -->       Create Tags based on AD groups in a CSV
   * -regexp         -->       Use a Regular expression instead of a text search;
                          requires another option
   * -tone       -->           Create TONE Tag instead of a TVM tag
   * --by_tag -->          Create a tag based off another Tag- 'category:value'
   * --by_cat -->          Create a tag by text or regexp in the value field of
                          another tag or group of tags
   * --by_val -->          Create a tag by text or regexp in the category field
                          of another tag or group of tags
   * --cc -->              Add a Tag to a new parent tag: Child Category
   * --cv -->              Add a Tag to a new parent tag: Child Value
   * -all    -->               Change Default Match rule of 'or' to 'and' when
                          creating parent/child tag relationships
   * -remove       -->         Remove this tag from all assets to support ephemeral
                          asset tagging

# Examples

    navi enrich tag --c "My Category" --v "My Value" --d "My description" --plugin 93561
    
    navi enrich tag --c "Application Vulns" --v "Java vulns" --name java
    
    navi enrich tag --c "Agent Group" --v "Linux Agents" --group "Linux"

    navi enrich tag --c "Corp Agents" --v "Agent Groups" --cc "Agent Group" --cv "Linux Agents"
    
    navi enrich tag --c "Business Unit A" --v "Daily Scan - Prod" --scanid 1234

    navi enrich tag --c "My custom" --v "Query Tag" --query "select uuid from assets where aes >= 700;"

    navi enrich tag --c "my tag on a tag" --v "Example" --name java --by_val "my search value"

    navi enrich tag --c "My tag by cpe" --v "CPE Example" --cpe "apache"

    navi enrich tag --c "My tag by cpe" --v "CPE Example" --cpe "cpe:/a:apache:http_server:2.4.57"

# Tag Special Options and nuances
Not every option in the 'enrich tag' command can be treated equal.  The majority of the commands hit an index or a table and return the asset_uuids to the tag processor in navi.  However there are a few special options that need a bit more context than the navi menu provides.

### Create a Tenable One tag instead of a Tenable VM tag - '-tone'
This option sends the asset_uuids in your query to the TONE tagging endpoint.  This endpoint requires a FF right now and is not widely available.

### Tagging with Regular Expressions
This is very advanced capability.  It allows you to look for 1 or 2 specific versions of an application, cpe or cve using regular expressions.  Make sure youre regex pattern is wrapped in double quotes.

### Tagging by AD groups - 'byadgroup'
This option was built with the expectation you have a csv from active directory with all of your computers and group associations.

### Tagging Agents that Missed a Scan in a time you specify
This option was built for a specific purpose. Identify and Scan agents that have missed a scan in the last {7} days.  Agents are on and off for long periods of time based on the users behavior.  If you have a lot of laptops on your network you may find that they could be missing a scan window and skewing your reporting.

### Tagging by Tags
The options '--by_val', '--by_tag' and 'by_cat' are used to limit your query to a particular tag.  For instance, if you needed to find assets for a particular application but in a specific business unit.

If you try and create a tag by just using one of these values, it will report 0 assets found and skip the tag creation.

### Tag Remove command '-remove'

This command is used to keep your tag as accurate as possible. If the type of grouping you have changes often, like those assets that are having credential issues.  You might tag these assets using '--plugin 104410'.  However, as you fix these issues, they will remain in the tag until you use the '-remove' option with the same tag name.

This command reaches out to the TVM api to get all of the assets in the tag and then remove assets 1999 at a time.  This can take some time if your tag has 100s of 1000s of assets.

### Query Example

Use Case: Tag all assets with a Critical Vulnerability - "Severity Tags: Critical"

    navi enrich tag --c "Severity Tags" --v "Critical" --query "select asset_uuid from vulns where severity='critical';"

Use Case: Tag a single asset

    navi enrich tag --c "Ownership" --v "Joe's Asset" --manual "c1ddce93-82d0-4a9c-a968-08c41ad99edd"
 
### Note on Description for Tags
Tag descriptions were added in versions earlier than version 6.  In version 8.5.x and higher, the date the tag was updated was added to provide more context and ability to troubleshoot issues.

### Note on Tagging assets
If you created a new Tag you will need to run an update on the assets to download the new Tag relationships.
This is especially important if you want to export using your newly created tag.  Give Tenable.io 90 seconds to process the tag before updating the database.

    navi config update assets

### Note on Tagging
There were a few limitations to tagging in releases prior to 6.4.14.  All known tagging limitations have been removed
