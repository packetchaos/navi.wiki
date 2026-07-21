# `navi config exclude`

Create or delete exclusions

```text
Usage: navi config exclude [OPTIONS]

  Create or delete exclusions

Options:
  --name TEXT                     The name of your exclusion  [required]
  --members TEXT                  The members of your exclusion, IPs or
                                  subnets
  --start TEXT                    The start time of the exclusion - YYYY-MM-DD
                                  HH:MM  [required]
  --end TEXT                      The end time of the exclusion - YYYY-MM-DD
                                  HH:MM  [required]
  --freq [ONETIME|DAILY|WEEKLY|MONTHLY|YEARLY]
                                  The frequency of the exclusion  [required]
  --day TEXT
  --c TEXT                        Category of the Tag you want to exclude
  --v TEXT                        Value of the Tag you want to exclude
  --help                          Show this message and exit.
```

↩ [[navi config]]
