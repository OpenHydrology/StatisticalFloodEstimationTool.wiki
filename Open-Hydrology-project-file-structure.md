In the simplest case, a typical file structure would be something like this:

```
Folder
  └ River Dee.CD3
  └ River Dee.AM  (optional)
  └ River Dee.ohp
  └ River Dee analysis report.txt
```

The Open Hydrology project file (`*.ohp`) could look like this:

```ini
[subject_site]
; File paths relative to project file
cd3_file = River Dee.CD3
am_file = River Dee.AM

[analysis]

  [[qmed]]
; One of: default (best available), amax_records, descriptors, 
; descriptors1999, area, channel_width
  method = default
; default (best available) or user-specified NRFA catchment number
  donor = default

  [[growth_curve]]
  method = default
```

We probably should be using the [configobj package] [1] to parse this to enable advanced ini-file features.

[1]: https://pypi.python.org/pypi/configobj