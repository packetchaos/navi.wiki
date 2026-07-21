# `navi action plan create`

Run Navi Tags in Strategic Groups

```text
Usage: navi action plan create [OPTIONS]

  Run Navi Tags in Strategic Groups

Options:
  --c TEXT                        Category of your Tag Rule  [required]
  --v TEXT                        Value of your Tag Rule  [required]
  --d TEXT                        Tag Description
  --method [plugin|name|group|output|scantime|scanid|query|cve|xrefs|route_id|cpe]
                                  Navi Tagging method  [required]
  --method_text TEXT              Test to pair with the Chosen Method
                                  [required]
  --option_one [plugin|histid|xid|xref-id|by_tag|by_cat|by_val]
                                  Navi option that alters the current Method
  --option_text TEXT              Text to pair with Option One alteration
  --option_two [tone|regexp]      Option to create a TOne Tag or use regular
                                  expressions
  --option_three [tone|regexp]    Option to create a TOne Tag or use regular
                                  expressions
  --help                          Show this message and exit.
```

↩ [[navi action plan]]
