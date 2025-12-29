# Purpose

The purpose of the "action plan" command is to streamline numerous tag operations. Previous to this command you would use a spreadsheet and the automation command or you would need to create a helper script containing all of your navi tag commands.

# What / How

When you create an action plan rule, it populates the 'rules' table in the navi.db database.  When you run the action plan the rules are loaded and they are run as a cli command. Query the rules table directly using 'navi explore data query' command or use the display command shown below. 

# Command Options

## "action plan create"

This command creates new tag rules in a table called 'rules' and is limited to commands typically used for regular operations.

*  --c -->                       Category of your Tag Rule  [required]
*  --v -->                        Value of your Tag Rule  [required]
*  --d -->                        Tag Description
*  --method --> [plugin|name|group|output|scantime|scanid|query|cve|xrefs|route_id]
                                  Navi Tagging method  [required]
*  --method_text -->              Test to pair with the Chosen Method
                                  [required]
*  --option_one --> [plugin|histid|xid|xref-id|by_tag|by_cat|by_val]
                                  Navi option that alters the current Method
*  --option_text -->              Text to pair with Option One alteration
*  --option_two  --> [tone|regexp]      Option to create a TOne Tag or use regular
                                  expressions
* --option_three --> [tone|regexp]    Option to create a TOne Tag or use regular
                                 expressions

## "action plan display"

This command will display all of the current rules.  If no rules exist you will see a black list '[]'.  
You can copy any rule and test the rule in your CLI terminal.

## "action plan run"

This command will run all of the rules in the navi.db.  Be sure to update the navi assets table if you are tagging 
assets by newly created tag values.

## "action delete rule {id}"

This command requires a rule ID before you can delete the rule.