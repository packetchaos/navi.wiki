# Purpose

The "explore uuid" command is used to find unknown information on knonwn assets.  Quickly explore vulnerabilities, compliance findings and informational findings on an asset with a simple command.  Asset information is crucial in deciding next steps in remediation activity.

# Use Cases
The majority of the options in the ip command are searching for specific plugins or plugin output.
This is the fastest way to get access to the most important data in vulnerability management and/or remediation activities.

When you're trying to chase down a vulnerability or addressing risk on a certain asset, you have lots of questions about the asset.

  * What software is on the asset? `navi explore uuid 192.168.1.100 -software`
  * When was the last reboot(WMI)? `navi explore uuid 192.168.1.100 --plugin 56467`
  * When was the last scan? `navi explore uuid 192.168.128.100 --plugin 19506`
  * Was the last scan authenticated? `navi explore uuid 192.168.128.100 --plugin 19506`
  * What ports are open? `navi explore uuid 192.168.128.100 --plugin 11219`
  * Who owns this asset(using Tags)? `navi explore uuid 192.168.128.100 -details`
  * What are all of the "info" plugins on the asset? `navi explore uuid 192.168.128.200 -info`
  * What CVES are on the asset? `navi explore uuid 192.168.1.1 -cves`
  * what Audit files have run on this asset? `navi explore uuid 0a0c0cdf-38a3-4725-9bef-dd191a34baf2 -audits`
    
All of these questions are answerable using the 'explore uuid' command to discover asset related information very quickly.  If you have duplicate IP address space you will need to use a UUID instead.  You can use `navi display assets` to get an asset's UUID.

# Command Options

## IP address or UUID queries - `navi explore uuid`
NOTE: 6.4.14 and later support using a UUID in addition to IP addresses.

  * --plugin TEXT --> Find Details on a particular plugin ID
  * -n -->            Netstat Established and Listening and Open Ports(requires verbosity)
  * -p -->            Patch Information
  * -t -->            Trace Route
  * -o -->            Process Information
  * -c -->            Connection Information
  * -s -->            Services Running(requires verbosity)
  * -r -->            Local Firewall Rules(requires verbosity)
  * -d -->            Scan Detail: 19506 plugin output
  * -patches -->      Missing Patches
  * -software -->     Find software installed on Unix of windows hosts
  * -outbound -->     Display outbound connections found by NNM
  * -exploit -->      Display exploitable vulnerabilities
  * -critical -->     Display critical vulnerabilities
  * -details -->      Details on an Asset: IP, UUID, Vulns, etc
  * -vulns -->        Display all vulnerabilities and their plugin IDs
  * -info -->         Display all info plugins and their IDs
  * -cves -->         Display all cves found on the asset
  * -compliance -->   Display all compliance findings for a given UUID

### ip - Examples

    navi explore uuid 192.168.1.1 --plugin 19506

    navi explore uuid 192.168.1.1 -details -software
    
    navi explore uuid 1a955d70-468e-4667-b558-e7559c5cec54 -vulns
    
    navi explore uuid 1a955d70-468e-4667-b558-e7559c5cec54 -compliance

# Recent Changes - 4/24/2025

The command "navi ip" changed to "navi explore uuid" and still allows for an IP or UUID to be entered in navi version 8.2.1
