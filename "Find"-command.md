## Find information - 'find'

While the 'ip' command helps find unknown information on known assets.  The
'find' command helps identify the unknown information on unknown assets.  For
instance, consider the following questions and the time it may take for you to
answer them.

  * What assets have port 21/ftp open? `navi find port 21`
  * How many assets took longer than 20 mins to scan? `navi find scantime 20`
  * What assets have credential failures? `navi find creds`
  * What assets are running Docker? `navi find docker`
  * What assets have java vulnerabilities? `navi find name java`
  * What linux assets have splunk package installed? `navi find plugin 22869 --output "splunk"`

All of these answers are discoverable using the find command.  While it is not a panacea at scale, it can help identify if the question at hand is worth your time to investigate.  To explain, if you run the `navi find port 21` command and find nothing vs finding 1000s, your action may change dramatically.


  * creds  -->     Find Assets with Credential Issues using plugin 104410
  * cves   -->     Find Assets that have a given CVE
  * docker  -->    Find Docker Hosts using plugin 93561
  * ghost   -->    Find Assets that have not been scanned in any Cloud
  * name    -->    Find Assets with a given port open
  * plugin  -->    Find Assets where a plugin fired
  * port    -->    Find Assets with a given port open
  * query   -->    Find Assets with a given port open
  * scantime -->   Find Assets where a plugin fired
  * webapp   -->   Find Potential Web Apps using plugin 1442 and 22964