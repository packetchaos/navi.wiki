# Purpose

The "enrich add" command is used to import asset data from another source such as a CMDB.  This can help reduce broad sweeping subnet scans if the focus of the scan is narrow such as a department or Business Unit. 

# Command Options

### Add assets manually or via a CSV file - `navi enrich add`

To add an asset you need an IP address; Everything else is optional.
If you are going to use a CSV file you need to structure it in this order: IP, Mac, Hostname, FQDN.
This is the order the information is parsed so getting it incorrect will cause errors.

   * --ip TEXT    -->    IP address(s) of new asset
   * --mac TEXT   -->    Mac Address of new asset
   * --netbios TEXT -->  NetBios of new asset
   * --fqdn TEXT  -->    FQDN of new asset
   * --hostname TEXT --> Hostname of new asset
   * --list - TEXT  -->  Import all assets in the CSV file
   * --source - TEXT --> Add the Source

# Examples

    navi enrich add --ip "192.168.1.1" --mac "01:02:03:04:05:06" --netbios "Netbios Name" --fqdn "myfqdn@domain.local" --hostname "myhostname" --source "commandline"
    
    navi enrich add --ip "192.168.1.2"

    navi enrich add --file my_csv_file.csv --source "My source"

# Recent Changes

The command 'navi add' changed to 'navi enrich add' in navi 8.2.1 on 4/24/25
