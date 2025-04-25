# Purpose

There is a lot of useful information in navi that others on your team may benefit from.  A simple way to share the output of a command is to mail yourself or someone else the output or export. 

# Important Security note

This capability is more of a proof-of-concept than a production capability and is not implemented with security as a focus.  If you are going to use it in production, create a dummy email account for navi to authenticate to for mailing out information. Navi sends your UN/PW through a TLS connection but it isn't as secure as using OAUTH 2.0.  

# Gmail

While there should be no reason this feature can not work with other mail providers; I've only tested with Gmail.  So, I might suggest setting up a gmail account for navi if you are going to use this feature.  After creating your new account go into Security Settings and turn on 'less secure app access'. In the future, I will look to incorporate OAUTH 2.0.  

# Requirements

This command requires the "navi config smtp" command be run and your SMTP information inputted.

# Command Options 

### Mail a report or an output of a command - `navi action mail`

* --message -->         Email a custom message for automation. Concatenate a navi command.
* --to -->              Email address to send to
* --subject TEXT -->    Subject of the email
* -v -->                Display a copy of the message on screen
* --file TEXT -->       File you want to attach to your email.

# Examples

    navi action mail --latest --to "your@email.com" --subject "This is my subject line" 

Send a Special note to support automation

    navi action mail --to "your@email.com" --subject "navi automation note" --message "Download Finished"

Send the output of a Navi command using --message

    navi action mail --to "your@email.com" --subject "WAS Report" --message "`navi was --sd 35b54d95-f1b5-40f1-a98e-4f4c82a2a719`"

Send an CSV attachment

    navi action mail --to "your@gmail.com" --subject "CSV Export" --message "See attached" --file "risk_report.csv"

# Recent Changes 8/17/2022

Navi mail was removed to from navi.  It was moved to another project of mine called willit.  This was to keep navi focused on T.io usecases.

# Recent Changes 4/24/25

The command "navi mail" was brought back to navi and changed to "navi action mail" to unlock alerting in navi version 8.2.1