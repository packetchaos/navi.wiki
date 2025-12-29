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


### Query Example

Use Case: Tag all assets with a Critical Vulnerability - "Severity Tags: Critical"

    navi enrich tag --c "Severity Tags" --v "Critical" --query "select asset_uuid from vulns where severity='critical';"

Use Case: Tag a single asset

    navi enrich tag --c "Ownership" --v "Joe's Asset" --manual "c1ddce93-82d0-4a9c-a968-08c41ad99edd"
 

### Note on Tagging assets
If you created a new Tag you will need to run an update on the assets to download the new Tag relationships.
This is especially important if you want to export using your newly created tag.  Give Tenable.io 90 seconds to process the tag before updating the database.

    navi config update assets

### Note on Tagging
There were a few limitations to tagging in releases prior to 6.4.14.  All known tagging limitations have been removed
