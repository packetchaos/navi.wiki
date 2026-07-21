# Emailing Reports

navi can email a report, an export, or the output of a command with `navi action mail`. It picks a
transport automatically: **[Resend](https://resend.com)** if an API key is configured, otherwise
classic **SMTP**.

## Transports

**Resend (recommended)** — no mail server, port, or mailbox password. Provide a key one of two
ways, then only the recipient is needed:

```bash
export RESEND_API_KEY=re_xxxxxxxx
# or store it in navi's config (prompted, never echoed):
navi config resend
```

Optionally set the sender with `export HOUNDS_FROM=reports@yourdomain.com` or via
`navi config resend`. With the default `onboarding@resend.dev` sender, Resend only delivers to the
address that owns the API key — to mail anyone else, verify a domain at
https://resend.com/domains and set the sender.

**SMTP (fallback)** — when no Resend key is present, navi uses the SMTP details from
`navi config smtp`.

## Command options

| Option | Purpose |
|--------|---------|
| `--to` | Recipient email address |
| `--subject` | Subject line |
| `--message` | Custom message, or the concatenated output of a navi command |
| `--file` | A file to attach (PDF, CSV, …) |
| `--html` | Path to an HTML file to render **as the email body** (rich formatting) |
| `-v` | Print a copy of what was sent |

## Examples

Attach a CSV export:

```bash
navi action mail --to you@example.com --subject "Risk Report" --message "See attached" --file risk_report.csv
```

Render an HTML report in the body (not as an attachment):

```bash
navi action mail --to you@example.com --subject "Exposure Summary" --html summary.html
```

Send the output of a navi command:

```bash
navi action mail --to you@example.com --subject "WAS Report" --message "$(navi was --sd <config-id>)"
```

## Notes

- HTML bodies render on both transports (a plaintext fallback is always included). Inline your CSS
  and use absolute image URLs — most mail clients strip `<style>` blocks and block remote images.
- On MCP, emailing is **double-gated**: the server needs `NAVI_MCP_ALLOW_WRITES=1` **and**
  `NAVI_EMAIL=1`. See [[MCP Server]].

For full setup details see `RESEND_SETUP.md` in the repository.
