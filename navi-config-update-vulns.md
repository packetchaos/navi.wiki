# `navi config update vulns`

Update the vulns Table

```text
Usage: navi config update vulns [OPTIONS]

  Update the vulns Table

Options:
  --days TEXT                     Limit the download to X # of days
  --exid TEXT                     Download using a specified Export ID
  --threads INTEGER               Control the threads to speed up or slow down
                                  downloads - (1-20)
  --c TEXT                        Isolate your update by a tag using the
                                  provided category
  --v TEXT                        Isolate your update by a tag using the
                                  provided value
  --state [open|reopened|fixed]   Isolate your update to a particular finding
                                  state
  --severity [critical|high|medium|low|info]
                                  Isolate your update to a particular finding
                                  state
  --vpr_score TEXT                Isolate your Vuln data to a VPR score
  --operator [gte|gt|lt|lte]      VPR operator
  --plugin_id INTEGER             Plugin ID(s) that you want downloaded. Use
                                  multiple values for multiple plugins
  --help                          Show this message and exit.
```

↩ [[navi config update]]
