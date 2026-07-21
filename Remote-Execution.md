# Remote Execution

`navi action push` runs a command on — or copies a file to — one or more Linux hosts over SSH. It
reads one SSH service account from navi's config, connects to each target in turn, reports the
remote exit status, and keeps going if a single host fails.

> This is remote code execution. Only point it at hosts you are authorized to administer. On MCP it
> is **double-gated** — the server needs `NAVI_MCP_ALLOW_WRITES=1` **and**
> `NAVI_REMOTE_CODE_EXECUTION=1`. See [[MCP Server]].

## One-time credential setup

Store an SSH service account once. You can use a password, a private key, or both:

```bash
# password auth
navi config ssh --username deploy

# key-based auth (press enter at the password prompt to leave it blank)
navi config ssh --username deploy --key ~/.ssh/id_ed25519
```

If you upgraded from a build without key support, re-run `navi config ssh` once so the new
`key_file` column is created — until then push falls back to password auth automatically.

## Flags

| Flag | Purpose |
|------|---------|
| `--command` | Command to run on the target(s), in double quotes. |
| `--file` | Local file to copy to the target(s). Mutually exclusive with `--command`. |
| `--dest` | Remote destination path for `--file`. Default `~/`. |
| `--run-after` | Command to run on each host after `--file` is copied (copy-then-run). |
| `--target` | A single IP or a comma-separated list. |
| `--targets-file` | File with one target per line (`#` comments and blanks ignored). |
| `--key` | SSH private key path, overriding the stored password for this run. |
| `--timeout` | Seconds to wait for a command/copy. Default `300`; raise for big updates. |
| `--wait-online` | After a reboot, wait up to N seconds for the host to return (0 = don't). |
| `--wait-interval` | Seconds between reconnection probes while `--wait-online` polls. |
| `--retries` | Retry on a *transport* failure up to N times (default 0). Commands that ran and failed are never retried. |
| `--retry-base` | First retry delay in seconds; doubles each attempt up to 60s. |
| `--log` | Append per-host results (timestamp, host, action, result, exit code, attempts) to a file. |

Supply `--command` or `--file` (not both), and at least one of `--target` / `--targets-file`.
Targets are processed one at a time (a rolling operation), and one host failing does not stop the
rest.

## Automating reboots, updates and installs

Long software update, with a raised timeout and a run log:

```bash
navi action push --targets-file webhosts.txt \
  --command "sudo DEBIAN_FRONTEND=noninteractive apt-get -y upgrade" \
  --timeout 1800 --retries 3 --log /var/log/navi-patch.tsv
```

Rolling reboot — reboot each host, wait up to 5 minutes for it to return, then move on:

```bash
navi action push --targets-file webhosts.txt --command "sudo reboot" \
  --wait-online 300 --wait-interval 15 --log /var/log/navi-reboot.tsv
```

Copy an install script and run it in one call:

```bash
navi action push --target 10.0.0.5 --file install.sh --dest /tmp/ \
  --run-after "sudo bash /tmp/install.sh" --timeout 900
```

## Notes

- **sudo** commands are rewritten to `sudo -S -p ''` so the password is read from stdin, never
  echoed. For unattended patching, a scoped sudoers `NOPASSWD` entry is cleaner still.
- **Reboots** (`reboot`, `shutdown -r`, `init 6`, `halt`, `poweroff`) are detected: push treats the
  dropped session as success and, with `--wait-online`, confirms the host returns.
- **Retries** are conservative: only pre-execution transport failures are retried, so a
  non-idempotent command can't be double-applied.
- Make commands non-interactive (`DEBIAN_FRONTEND=noninteractive`, `-y`) — push has no TTY to
  answer prompts.

For the complete reference see `PUSH.md` in the repository.
