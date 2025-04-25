# Purpose

As you know tags are kind of a thing in the cloud and using them in T.io enriches the VM data and makes managing VM workloads easier.  Navi integrates with AWS via the Boto3 python SDK.  Currently, you authenticate via the command-line and as such should be used in Container workloads to reduce any security implications.  If you have gone through the effort to tag assets in your AWS deployment than there is little sense to replicate that effort in another platform.  The goal here is to migrate your tag and AWS asset relationships to the Tenable.io platform.

# Requirements

You will need an AWS account that has "Describe tags" and a pair of AWS API keys.

# Command Options

### Migrate - Migrate AWS tags to Tenable.io `navi enrich migrate`

* --region  --> "Enter your region Ex: us-west-1"
* --a  --> "Enter your AWS access Key"
* --s  --> "Enter your AWS secret Key"

#Example:

    navi migrate --region "us-west-1" --a <AWS ACCESS KEY> --s <AWS SECRET KEY>

# Recent Changes

The "navi migrate" command changed to "navi enrich migrate" in navi 8.2.1.
