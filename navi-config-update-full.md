# `navi config update full`

Perform a full update (30d Vulns / 90d Assets); Delete the current Database

```text
Usage: navi config update full [OPTIONS]

  Perform a full update (30d Vulns / 90d Assets); Delete the current Database

Options:
  --threads INTEGER               Control the threads to speed up or slow down
                                  downloads - (1-20)
  --days TEXT                     Limit the download to X # of days
  --c TEXT                        Isolate your update to a tag using the
                                  provided category
  --v TEXT                        Isolate your update to a tag using the
                                  provided value
  --state [open|reopened|fixed]   Isolate your update to a particular finding
                                  state
  --severity [critical|high|medium|low|info]
                                  Isolate your update to a particular finding
                                  severity
  --help                          Show this message and exit.
```

↩ [[navi config update]]
