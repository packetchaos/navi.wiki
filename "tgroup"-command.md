## Create Target Groups by Cloud Connector or IPs - 'tgroup'
Target groups are an additional way to scan a group of assets.  However,
it is challenging to scan assets automatically when they are extremely
dynamic or short lived.  For instance, what if you wanted to automate a
non-credentialed scan on the external interface and an authenticated
scan on the internal interface of a cloud asset?

* --name         Create Target Group with the following Name
* --ip           Create Target Group by Ip(s) or subnet(s) separated by coma
* -aws           Turn AWS assets found by the connector into a Target Group
* -gcp           Turn GCP assets found by the connector into a Target Group
* -azure         Turn Azure assets found by the connector into a Target Group
* --days         Set the number of days(30 default) for the IPs found by the connector. Requires: aws, gcp, or azure

### Examples

    navi tgroup --name "By IP" --ip "192.168.128.0/24, 192.168.56.1"
    
    navi tgroup --name "AWS Assets Found in 7 days" -aws --days 7
    
    navi tgroup --name "AWS Assets Privte IPs" -aws -priv
    
    navi tgroup --name "AWS Assets Public IPs" -aws -pub