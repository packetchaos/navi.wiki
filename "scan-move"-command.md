# Purpose

If you are developing your own automation tools or command-line interface to Tenable.io, you likely have a Tenable.io lab instance.  If not, I might suggest one ;). Anyways, the 'move' command enables you to move scans from your production container to your Lab container so you can test with real data.

# Command Options

If you do not specify a "Scan ID" navi will download all of the completed scans and import them to the destination container. 

  * --a TEXT -->        T.io Destination Access Key
  * --s TEXT -->        T.io Destination Secret Key
  * --limit INTEGER -->  Limit History download to a number of completed scans; default is 1
  * --scanid TEXT -->   Limit the Download to one scan ID

# Examples

Move the last completed scans from Prod to the Lab

    navi scan move --a 697cbb12a358606c673c95ccd8c8a8b23a2c7fe6cdfbc8kahsdkfhkashfdkasf --s 7457773f3d09c94e9c34308e8da54be9247ljajsdlfjlajsdflasldkfj

Move the last 10 completed scans for each scan from Prod to the lab

    navi scan move --a 697cbb12a358606c673c95ccd8c8a8b23a2c7fe6cdfbc8kahsdkfhkashfdkasf --s 7457773f3d09c94e9c34308e8da54be9247ljajsdlfjlajsdflasldkfj --limit 10

Move scan 13 to the lab

    navi scan move --a 697cbb12a358606c673c95ccd8c8a8b23a2c7fe6cdfbc8kahsdkfhkashfdkasf --s 7457773f3d09c94e9c34308e8da54be9247ljajsdlfjlajsdflasldkfj. -scanid 13