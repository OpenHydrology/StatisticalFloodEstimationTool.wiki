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
Software = "Statistical Flood Estimation Tool, Open Hydrology"
Version = 0.0.2
Date saved = Fri Jan  2 21:22:25 2015
User = nut67271
Catchment_name = River Name at Location (####)
[File paths]
ini_file = River Name.ini
cds_file = River Name.cd3
am_file = River Name.am
pot_file = River Name.pt
markdown_analysis_report = River Name.md
checksum = River Name.md5
[Supplementary information]
catchment = Catchment
location = location
purpose = State purpose of assessment
authors_notes = Author's notes
author_signature = Not signed
checkers_notes = Checkers's notes
checker_signature = Not signed
cds_notes = Your notes
[Analysis]
[[qmed]]
comment = Notes on QMED
user_supplied_qmed = -
estimate_method = amax_records
donor_station_limit = 5
donor_search_limit = 500.0
donor_method = default
idw_weight = 3
adopted_donors = Oykel at Easter Turnaig (3003), Alness at Alness (4003), Inver at Little Assynt (95001), Bran at Dosmucheran (4006), Meig at Glenmeanie (4005)
keep_rural = True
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
2. Analyses are run with default (i.e. best practice) settings with all calculations undertaken using the floodestimation library
3. User adds comments/tweaks application of methods and makes decisions.
4. User saves ohp file which is a zipped archive of above files with all comments and user decisions saved to the ini.  The user has the choice to write the files to a directory therefore not archiving, this would faciliate the use of version control software.  The catchment cds, pot and am are saved to the appropriate files.  Cds can be saved using cd3 or csv format.  A md5 can also be written.  Comments on changes to cds stored within the comments area at the end of the cd3  file format.
4. If user makes different choices → ohp file (folder) is updated accordingly
5. User generates report containing all input parameters, details on methods and results (using a method based on the Auto - Hydrology library.

[1]: https://pypi.python.org/pypi/configobj