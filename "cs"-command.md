## Display Containers analyzed by Tenable
     
    navi display containers

## Container Security Information - `navi cs`
  * report TEXT    -->     Display Vulns of CVSS 7 or above by Container ID.
     * --container TEXT  Report CVSS 7 or above by '/repository/image/tag'
     * --docker TEXT     Report CVSS 7 or above by Docker ID
  * comply TEXT   -->      Check to see if your container complies with your Policy

### cs - Examples

    navi cs report  48b5124b2768

    navi cs comply 48b5124b2768