# `navi config update everything`

Update Everything:Assets, Vulns, Audits, Agents, Fixed, EPSS, WAS, Software and Certs

```text
Usage: navi config update everything [OPTIONS]

  Update Everything:Assets, Vulns, Audits, Agents, Fixed, EPSS, WAS, Software
  and Certs

Options:
  --threads INTEGER               Control the threads to speed up or slow down
                                  downloads - (1-20)
  --days INTEGER                  Limit the download to X # of days
  --c TEXT                        Isolate your update to a tag using the
                                  provided category
  --v TEXT                        Isolate your update to a tag using the
                                  provided value
  --state [open|reopened|fixed]   Isolate your update to a particular finding
                                  state
  --severity [critical|high|medium|low|info]
                                  Isolate your update to a particular finding
                                  severity
  -apps                           Avoid updating the WAS tables
  -audits                         Avoid updating the compliance table
  -fixes                          Avoid updating the fixed table
  --help                          Show this message and exit.
```

↩ [[navi config update]]
