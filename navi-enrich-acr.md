# `navi enrich acr`

Adjust ACRs in Tenable One by tag

```text
Usage: navi enrich acr [OPTIONS]

  Adjust ACRs in Tenable One by tag

Options:
  --score TEXT         Set the ACR score
  --mod [set|inc|dec]  Increases/Decreases or Sets the ACR value  [required]
  --c TEXT             Tag Category to use  [required]
  --v TEXT             Tag Value to use  [required]
  --note TEXT          Enter a Note to your ACR update
  -business, -b        Add Business Critical To ACR Change Reason(s)
  -compliance, -c      Add Compliance To ACR Change Reason(s)
  -mitigation, -m      Add Mitigation Controls To ACR Change Reason(s)
  -development, -d     Add Development To ACR Change Reason(s)
  --help               Show this message and exit.
```

↩ [[navi enrich]]
