# Navi General Usage
Before you begin you need the Keys! The program will continue to error out without valid API keys.
Note: The keys will not show up on the screen; similar to a password prompt; unless you use the `-clear` option.

    navi config keys

Alternatively, to support automation, you can add your keys with a single command

    navi config keys --a your-access-key  --s your-secret-key

There are 24 core commands:
  * access -->    Change Access Control Permissions
  * add    -->    Add an asset to Tenable.io from another source via CLI
  * agent  -->    Perform common tasks against Agents and Agent Groups
  * api    -->    Explore the API using simple GET requests ex: 'navi api /scans
  * attribute --> Create and Assign Custom Attributes
  * cancel  -->   Choose your export type --> assets: '-a' or vulns: '-v'
  * compare -->   Pull out CVE data into a nice CSV
  * delete  -->   Delete objects from Tenable IO
  * deploy  -->   Deploy Navi Tag Center using a Docker container: navigate to...
  * display  -->  Display information found in Tenable.io
  * export  -->   Export Tenable.io Data
  * find   -->    Discover assets with Open ports, Running containers and more
  * ip    -->     Get Asset details based on IP or UUID
  * keys   -->    Enter or Reset your Keys
  * lumin   -->   Adjust ACRs in Lumin by tag
  * migrate  -->  Migrate AWS Tags to T.io tags by Instance ID
  * network  -->  Create, Change Networks or Display Assets in a network
  * scan   -->    Create and Control Scans
  * sla    -->    Set, Reset and Calculate SLAs
  * tag   -->     Create a Tag Category/Value Pair
  * tgroup  -->   Migrate Target Groups to Scans or Tags and Create Target...
  * update  -->   Update the local Navi repository - saved in your current dir
  * user    -->   Enable, Disable or add users
  * usergroup --> Create a user group or Add/remove a user from a user group

# Recent Changes 8/17/2022

Some commands were removed in 7.0.1 and others were consolidated.  The above list is the current core commands as of 7.0.1
