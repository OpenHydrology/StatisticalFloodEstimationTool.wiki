The proposed file structure would be something like the below.  The proposed structure is flexible and expandable allowing for example a FGC to be imported/exported between projects or even the expansion of the software to allow a catchment to be assessed for low flows, flood flows etc within one project file.

```
Folder - (Future development to zip this folder and call it a Open Hydrology project file (`*.ohp`))
  └ River Dee.CD3  (alternatively: .csv)
  └ River Dee.AM   (optional amax series)
  └ River Dee.POT  (optional peak over threshold series)
  └ River Dee.qt  (optional flow time series in csv format)
  └ River Dee.ini
  └ River Dee.rpt  (optional report in Markdown or plain text?)
  └ River Dee.md5 (optional md5 checksum of all files to provide robust digital signing of calc)
  └ River Dee.sqlite (optional copy of the flows and cds dataset used for the calculation)
```

The Open Hydrology project file (`*.ini`) could look like this:

```ini
[File paths]
; File paths relative to project file
cds_file = River Dee.CD3
am_file = River Dee.AM
pot_file = River Dee.POT
checksum = River Dee.md5

[Supplementary information]
catchment_description = ""
purpose = ""
authors_notes = ""
author_signature = ""
checkers_notes = ""
checker_signature = ""
channel_witdth = 1.0

[Cds_comments]
outlet_ngr = ""
centroid_ngr = ""
dtm_area = ""
altbar = ""
apsbar = ""
apsvar = ""
bfihost = ""
dplbar = ""
dpsbar = ""
farl = ""
fpext = ""
ldp = ""
propwet = ""
rmed_1h = ""
rmed_1d = ""
rmed_2d = ""
saar = ""
saar4170 = ""
sprhost = ""
urbconc1990 = ""
urbext1990 = ""
urbloc1990 = ""
urbconc2000 = ""
urbext2000 = ""
urbloc2000 = ""
[Analysis]
[[qmed]]
comment = ""
user_supplied_qmed = 0.0
estimate_method = default
donor_method = default
donor = 1001, 1002
adjust for urbanisation = True
urban_method = default
[[fgc]]
comment = ""
adopted = fgc1
[[[fgc1]]]
comment = ""
method = pooling
pooling_group = 1001, 1002
weighting_method = default
[[[fgc2]]]
comment = ""
method = fssr14
hydrological_region = 1
```

This will be done using the [configobj package] [1] to parse this to enable advanced ini-file features.


A typical workflow would be:

1. Open CD3 file in Open Hydrology software package (or start with blank session and manually enter values)
2. Analyses are run with default (i.e. best practice) settings with all calculations and parameters stored in the catchment, qmed and fgc objects (not gui text fields)
3. User adds comments/tweaks application of methods and makes decisions
4. User saves ohp file (for now folder) with all comments and user decisions saved to the ini.  In effect saving the catchment, qmed and fgc objects {faph: "objects" is a bit vague, we should be saving input data/parameters only}.  The catchment cds, pot and am are saved to the appropriate files.  Cds can be saved using cd3 or csv format.  A md5 can also be written.
4. If user makes different choices → ohp file (folder) is updated accordingly
5. User generates report containing all input parameters, details on methods and results.

[1]: https://pypi.python.org/pypi/configobj