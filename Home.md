# Navi - The Tenable.io Swiss Army Knife
A command-line tool which leverages the Tenable.io API to automate common tasks
in Cyber Exposure or Vulnerability Management.

    *** This tool is not an officially supported Tenable project ***
    
    *** Use of this tool is subject to the terms and conditions identified below,
     and is not subject to any license agreement you may have with Tenable ***

## Important Notes

    Navi is being converted to use pytenable as it's base.  Many of the commands
    have already been converted to using pytenable.

Navi will download the entire data-set(90 days) locally after API keys are
entered and the update command is used! To download Vulnerability data and Asset data you have to be an Administrator in Tenable.io.

All Vulns and All Assets are downloaded into a SQLLITE database named navi.db in the current directory.
 
 Most of the API calls nessessary to make navi work require access to
 your all of the available data.  Tenable.io has a 5000 record limit so Navi utilizes the Export API.
 
 The data will not be updated until you run the update command.  Keep this in mind when adding elements to Tenable.io like Tags.
 Compliance data will need to be downloaded seperately as it is not apart of the update full process.
 
    navi update full
    
 Alternatively you can select which export you want to update:
 
    navi update assets
    
    navi update vulns
    
    navi update compliance
    
    navi update was
 
 Furthermore, you can limit how much data is downloaded by using the --days command
 
    navi update assets --days 2
 
 You can even specify your export id.
 
    navi update vulns --exid 123456-987654-asdfgh-jklopi-ididis
    
 You can also control the amount of threads used for downlaods (1-10)
 The Default thread value is 10.
 
    navi update compliance --threads 4