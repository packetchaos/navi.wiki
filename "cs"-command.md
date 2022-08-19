# Purpose

The Purpose of the 'cs' command is to give you insight into container compliance or vulns over CVSS 7 on your containers.  You will need to use the 'navi display containers' command to get the docker ID or 'repo/image/tag' details to use the 'report' or 'comply' commands.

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

# Recent Changes 8/17/2022

The 'navi cs' commands were removed in 7.0.1 due to API changes.  Cloud Security and Container Security use-cases will be added at a later date