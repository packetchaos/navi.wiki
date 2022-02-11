# Identify Tags without permissions and apply CanUse permission to each tag.

### Import note - You must run `navi update assets --days 365` to pull all of your tag data.

`navi access`

Confirm when promoted.

The script will pull all of your permissions and compare them to all of your tags; identify those that have no permissions and create a new permission for each one.