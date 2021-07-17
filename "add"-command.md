### Add assets manually or via a CSV file - 'add'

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

### add examples

    navi add --ip "192.168.1.1" --mac "01:02:03:04:05:06" --netbios "Netbios Name" --fqdn "myfqdn@domain.local" --hostname "myhostname" --source "commandline"
    
    navi add --file my_csv_file.csv --source "My source"
