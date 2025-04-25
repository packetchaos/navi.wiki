# Purpose

While the 'explore uuid' command helps find unknown information on known assets.  The 'explore data' command helps identify the unknown information on unknown assets.  For instance, consider the below use-cases and the time it may take for you to answer them.

# Use-cases

  * What assets have port 21/ftp open? `navi explore data port 21`
  * How many assets took longer than 20 mins to scan? `navi explore data scantime 20`
  * What assets have credential failures? `navi explore data creds`
  * What assets are running Docker? `navi explore data docker`
  * What assets have java vulnerabilities? `navi explore data name java`
  * What linux assets have splunk package installed? `navi explore data plugin 22869 --output "splunk"`
  * What assets have CISA Known Exploits? `navi explore data xref "CISA"`

All of these answers are discoverable using the find command.  While it is not a panacea at scale, it can help identify if the question at hand is worth your time to investigate.  To explain, if you run the `navi find port 21` command and find nothing vs finding 1000s, your action may change dramatically.

# Command Options 

## Find information - `navi find`

  * creds  -->     Find Assets with Credential Issues using plugin 104410
  * cves TEXT  -->     Find Assets that have a given CVE
  * docker  -->    Find Docker Hosts using plugin 93561
  * ghost   -->    Find Assets that have not been scanned in any Cloud
  * name   TEXT -->    Find Assets with a given port open
  * plugin TEXT -->    Find Assets where a plugin fired
  * port  INT  -->    Find Assets with a given port open
  * query  TEXT -->    Find Assets with a given port open
  * scantime INT -->   Find Assets where a plugin fired
  * webapp  TEXT -->   Find Potential Web Apps using plugin 1442 and 22964
  * xrefs  TEXT-->   Find Assets that have a Cross Reference Type and/or ID

# Examples

    navi explore data cves

    navi explore data docker
  
    navi explore data ghost

    navi explore data scantime 20

    navi explore data plugin 19506

# Recent Changes - 4/24/2025

The command "navi find" changed to "navi explore data" in navi 8.2.1.