In the simplest case, a typical file structure would be something like this:

```
Folder
  └ River Dee.CD3  (alternatively: .csv)
  └ River Dee.AM   (optionally)
  └ River Dee.ohp
  └ River Dee analysis report.txt
```

The Open Hydrology project file (`*.ohp`) could look like this:

```ini
[subject_site]
; File paths relative to project file
cd3_file = River Dee.CD3
csv_file = 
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

A typical workflow would be:

1. Open CD3 file in Open Hydrology software package
2. Analyses are run with default (i.e. best practice) settings
3. ohp file is automatically generated with default settings
4. If user makes different choices → ohp file is updated accordingly
5. User generates report containing all input parameters, details on methods and results.

[1]: https://pypi.python.org/pypi/configobj