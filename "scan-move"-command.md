# Purpose

If you are developing your own automation tools or command-line interface to Tenable.io, you likely have a Tenable.io lab instance.  If not, I might suggest one ;). Anyways, the 'move' command enables you to move scans from your production container to your Lab container so you can test with real data.

# Command Options

If you do not specify a "Scan ID" navi will download all of the completed scans and import them to the destination container. 

  * --a TEXT -->        T.io Destination Access Key
  * --s TEXT -->        T.io Destination Secret Key
  * --limit INTEGER -->  Limit History download to a number of completed scans; default is 1
  * --scanid TEXT -->   Limit the Download to one scan ID