## Scan Commands
  * change  --> Change Ownership
  * create  --> Quickly Scan a Target
  * details --> Display Scan Details
  * hosts  -->  Display Hosts found by a scan
  * latest -->  Display the Latest scan information
  * pause  -->  Pause a running Scan
  * resume -->  Resume a paused Scan
  * start  -->  Start a valid Scan
  * status -->  Get Scan Status
  * stop   -->  Stop a Running Scan

### Change Scanner Ownership

First See what scans a user owns

    navi scan change --who "admin@your.login"

Then tansfer the scans owned by User A to User B

    navi scan change --owner "userA@your.login" --new "userB@your.login"


### Create a Scan "scan create"
* --plugin - Plugin required for Remediation Scan")
* --cred - UUID of your intended credentials")
* -discovery - Scan using the Discovery Template")
* --custom - Scan using a custom Scan Template")
* --scanner - help="Scanner ID")

### Examples

    navi scan create 192.168.128.1 -scanner 123456
    
    navi scan create 192.168.128.0/24 -discovery
    
    navi scan create 192.168.128.2 -scanner <scanner id> --cred <cred uuid> --plugin <plugin>

### Workflow
  * A basic Policy is used by default. Use -discovery or -custom alter
  * If -scanner option is missing you will be prompted to enter in your scanner ID after displaying your scanners
  * Scan will immediately kick off

### Control your scans
    navi scan pause 13

    navi scan resume 13

    navi scan stop 13

    navi scan start 13

### Find Available scanners
    navi display -scanners

### Find details of a certain scan

    navi scan details 13
