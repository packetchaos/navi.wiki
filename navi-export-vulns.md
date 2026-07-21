# `navi export vulns`

Export All Vulnerability data in the Navi Database to a CSV

```text
Usage: navi export vulns [OPTIONS]

  Export All Vulnerability data in the Navi Database to a CSV

Options:
  --file TEXT                     Name of the file excluding '.csv'
  --c TEXT                        Export by tag with the following Category
                                  name
  --v TEXT                        Export by tag with the Tag Value; requires
                                  --c and Category Name
  --severity [critical|high|medium|low|info]
                                  Export vulns by severity
  --plugin TEXT                   Export vulns by plugin ID
  --name TEXT                     Export vulns with text or REGEX in the
                                  plugin name
  --output TEXT                   Export vulns with text or REGEX in the
                                  plugin output
  --cve TEXT                      Export vulns by CVE ID
  --xrefs TEXT                    Export vulns by Cross References like 'CISA'
  -regexp                         Use a Regular expression instead of a text
                                  search; requires another option(name,
                                  output, cve, xrefs
  --help                          Show this message and exit.
```

↩ [[navi export]]
