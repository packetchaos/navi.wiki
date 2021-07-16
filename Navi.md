# Navi - The Tenable.io Swiss Army Knife
A command-line tool which leverages the Tenable.io API to automate common tasks
in Cyber Exposure or Vulnerability Management.

    *** This tool is not an officially supported Tenable project ***
    
    *** Use of this tool is subject to the terms and conditions identified below,
     and is not subject to any license agreement you may have with Tenable ***

Tenable.io has a 5000 record limit so Navi utilizes the Export APIs.

All Vulns(30 days) and All Assets(90 days) are downloaded into a SQLLITE database named navi.db in the current directory after running the "navi upate full" command. Compliance data will need to be downloaded separately as it is not apart of the "navi update full" process.
 
The data will not be updated until you run the update command.  Keep this in mind when adding elements to Tenable.io like Tags.

    navi update full
    
 Alternatively you can select which export you want to update.  This is helpful when updating tags for instance; rather than doing an "navi update full" you can specify the assets table be updated which contain the tag relationships:
 
    navi update assets
    
    navi update vulns
    
    navi update compliance
    
    navi update was
 
 Furthermore, you can limit how much data is downloaded by using the --days command
 
    navi update assets --days 2
 
 You can even specify your export id.
 
    navi update vulns --exid 123456-987654-asdfgh-jklopi-ididis
    
 You can also control the amount of threads used for downloads (1-10)
 The Default thread value is 10.
 
    navi update compliance --threads 4