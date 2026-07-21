# `navi enrich tag`

Create a Tag Category/Value Pair

```text
Usage: navi enrich tag [OPTIONS]

  Create a Tag Category/Value Pair

Options:
  --c TEXT               Create a Tag with the following Category name
                         [required]
  --v TEXT               Create a Tag Value; requires --c and Category Name or
                         UUID  [required]
  --d TEXT               Description for your Tag
  --cve TEXT             Tag based on a CVE ID
  --cpe TEXT             Tag based on a CPE
  --plugin TEXT          Create a tag by plugin ID
  --output TEXT          Create a Tag based on the text in the output.
                         Requires --plugin
  --name TEXT            Create a Tag by the text found in the Plugin Name
  --group TEXT           Create a Tag based on a Agent Group
  --xrefs TEXT           Tag by Cross References like CISA
  --xid, --xref-id TEXT  Specify a Cross Reference ID
  --route_id TEXT        Tag assets by a Route ID in the vuln_route table.
  --port TEXT            Create a Tag based on Assets that have a
                         vulnerability on a port.
  --file TEXT            Create a Tag based on IPs in a CSV file.
  --scantime TEXT        Create a Tag for assets that took longer than
                         supplied minutes
  --scanid TEXT          Create a tag by Scan ID
  --histid TEXT          Focus on a specific scan history; Requires --scanid
  --query TEXT           Use a custom query to create a tag.
  --manual TEXT          Tag assets manually by supplying the UUID
  --missed TEXT          Tag Agents that missed authentication in given number
                         of days
  --byadgroup TEXT       Create Tags based on AD groups in a CSV
  -regexp                Use a Regular expression instead of a text search;
                         requires another option
  -tone                  Create TONE Tag instead of a TVM tag
  --by_tag TEXT          Create a tag based off another Tag- 'category:value'
  --by_cat TEXT          Create a tag by text or regexp in the value field of
                         another tag or group of tags
  --by_val TEXT          Create a tag by text or regexp in the category field
                         of another tag or group of tags
  --cc TEXT              Add a Tag to a new parent tag: Child Category
  --cv TEXT              Add a Tag to a new parent tag: Child Value
  -all                   Change Default Match rule of 'or' to 'and' when
                         creating parent/child tag relationships
  -remove                Remove this tag from all assets to support ephemeral
                         asset tagging
  --help                 Show this message and exit.
```

↩ [[navi enrich]]
