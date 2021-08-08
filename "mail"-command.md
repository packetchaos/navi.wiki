# Purpose

There is a lot of useful information in navi that others on your team may benefit from.  A simple way to share the output of a command is to mail yourself or someone else the output. 

# Important Security note

This capability is more of a proof-of-concept than a production capability and is not implemented with security as a focus.  If you are going to use it in production, create a dummy email account for navi to authenticate to for mailing out information. 

# Gmail

While there should be no reason this feature can not work with other mail providers; I've only tested with Gmail.  So, I might suggest setting up a gmail account for navi if you are going to use this feature.  After creating your new account go into Security Settings and turn on 'less secure app access'.  

# Requirements

This command requires the "navi smtp" command be run and your SMTP information inputted.

# Command Options 

### Mail a report or an output of a command - `navi mail`

* -latest -->      Mail a report of the latest scan: Same output as "report -latest"
* -consec -->      Mail a report of the ConSec Summary: Same output as "list -containers"
* -webapp -->      Mail a report of the WebApp Summary
* --message -->    Email a custom message for automation. Concatenate a navi command.
* --to -->         Email address to send to
* --subject -->    Subject of the email
* -v -->          Display a copy of the message on screen

# Examples

    navi mail --latest --to "your@email.com" --subject "This is my subject line" 

Send a Special note to support automation

    navi mail --to "your@email.com" --subject "navi automation note" --message "Download Finished"

Send the output of a Navi command using --message

    navi mail --to "your@email.com" --subject "WAS Report" --message "`navi was --sd 35b54d95-f1b5-40f1-a98e-4f4c82a2a719`"