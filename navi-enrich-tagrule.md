# `navi enrich tagrule`

Create Tag rules in tenable VM

```text
Usage: navi enrich tagrule [OPTIONS]

  Create Tag rules in tenable VM

Options:
  --c TEXT       Create a Tag with the following Category name
  --v TEXT       Create a Tag Value; requires --c and Category Name or UUID
  --d TEXT       Description for your Tag
  --filter TEXT  Filter used to tag assets
  --action TEXT  Type of operator
  --value TEXT   Filter value
  --multi TEXT   A well crafted pytenable list of tuples
  --file TEXT    Create a tag rule by IP addresses found in a CSV
  -any           Change the default from 'and' to 'or
  --help         Show this message and exit.
```

↩ [[navi enrich]]
