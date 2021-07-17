# Navi General Usage
Before you begin you need the Keys! The program will continue to error out without valid API keys.
Note: The keys will not show up on the screen; similar to a password prompt; unless you use the `-clear` option.

    navi keys

Alternatively, to support automation, you can add your keys with a single command

    navi keys --a your-access-key  --s your-secret-key

There are 25 core commands:
 * add        Manually add an asset to Tenable.io
 * agroup     Create an Access group Based on a Tag or Agent Group
 * api        Test the API ex: scans
 * cs         Interact with the Container Security API
 * delete     Delete objects from Tenable IO
 * display    Display or Print information found in Tenable.io
 * export     Export Tenable.io Data
 * find       Discover what is in Tenable.io
 * http       Spin up a http server to extract data from the Docker container
 * ip         Get IP specific information
 * keys       Enter or Reset your Keys
 * listen     Open up a Netcat listener to accept files over port 8000
 * lumin      Adjust ACRs in Lumin by tag
 * mac        Enter in a Mac Address to find the Manufacturer
 * mail       Mail yourself a Report
 * network    Create, Change Networks or Display Assets in a network
 * scan       Create and Control Scans
 * smtp       Enter or Overwrite your SMTP information
 * tag        Create a Tag Category/Value Pair
 * tgroup     Create a Target Group
 * update     Update local repository
 * user       Enable, Disable or add users
 * usergroup  Create a group or Add/remove a user from a group
 * was        Interact with WAS V2 API
 * migrate    Migrate AWS tags to T.io tags
