### Mail a Report
* -latest -->      Mail a report of the latest scan: Same output as "report -latest"
* -consec -->      Mail a report of the ConSec Summary: Same output as "list -containers"
* -webapp -->      Mail a report of the WebApp Summary
* --message -->    Email a custom message for automation. Concatinate a navi command.
* --to -->         Email address to send to
* --subject -->    Subject of the email
* -v -->          Display a copy of the message on screen

### mail examples

    navi mail --latest --to "your@email.com" --subject "This is my subject line" 

Send a Special note to support automation

    navi mail --to "your@email.com" --subject "navi automation note" --message "Download Finished"

Send the output of a Navi command using --message

    navi mail --to "your@email.com" --subject "WAS Report" --message "`navi was --sd 35b54d95-f1b5-40f1-a98e-4f4c82a2a719