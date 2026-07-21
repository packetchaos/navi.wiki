# `navi action push`

Push a command or file to one or more Linux targets over SSH

```text
Usage: navi action push [OPTIONS]

  Push a command or file to one or more Linux targets over SSH

Options:
  --command TEXT           Command you want to run in double-quotes
  --target TEXT            Target IP - a single IP or a comma-separated list
                           (10.0.0.1,10.0.0.2)
  --targets-file TEXT      Path to a file with one target per line (# comments
                           and blank lines ignored)
  --file TEXT              Local file to push to the target(s)
  --dest TEXT              Remote destination path for --file (the SSH user's
                           home by default)  [default: ~/]
  --run-after TEXT         Command to run on each target after --file is
                           copied (copy-then-run)
  --key TEXT               Path to an SSH private key for key-based auth
                           (overrides the stored password)
  --timeout INTEGER        Seconds to wait for a command/copy to finish (raise
                           it for big updates)  [default: 300]
  --wait-online INTEGER    After a reboot, wait up to N seconds for the host
                           to come back (0 = don't wait)
  --wait-interval INTEGER  Seconds between reconnection probes while --wait-
                           online is polling  [default: 15]
  --log TEXT               Append per-host results (timestamp, host, action,
                           result, exit code) to this file
  --retries INTEGER        Retry a host on a transport failure (SSH couldn't
                           connect) up to N times. Only pre-execution failures
                           are retried - a command that ran and failed is not.
                           [default: 0]
  --retry-base INTEGER     First retry delay in seconds; it doubles each
                           attempt up to 60s  [default: 5]
  --help                   Show this message and exit.
```

↩ [[navi action]]

**See also:** [[Remote Execution]]
