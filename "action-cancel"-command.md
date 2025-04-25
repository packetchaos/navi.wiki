# Purpose

Sometimes you may need to cancel an export. 

# Command Options

## Cancel an Export - `navi action cancel`

  * -a -->     Cancel an Asset export
  * -v -->     Cancel an Vulnerability Export
  

# Examples

    navi action cancel b05e85dc-d045-42e4-8c7d-68f67a2ef89a -a

    navi action cancel b05e85dc-d045-42e4-8c7d-68f67a2ef89a -v

# Recent Changes

The command 'navi cancel' converted to 'navi action cancel' in navi 8.2.1 on 4/24/25
To Display exports which could be canceled

    navi display exports -a

    navi display exports -v 
