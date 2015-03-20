`ParseSNCprm()` extracts data from a SNC Profiler movie file (.prm) and returns the contents of the file as a MATLAB structure.  See below for a full list of the structure fields returned.  This function will display a progress bar while it loads (unless MATLAB was executed with the `-nodisplay`, `-nodesktop`, or `-noFigureWindows` flags).

The second input parameter can either contain one or multiple files.  If multiple files are selected, the returned data is a concatenation of all measured profiles.  However, only the header data (array calibration, background, ignore flags, etc) for the last file is returned.

If a given field is not found, this function will gracefully ingore it and the returned structure will not contain the field. If the field is found but no contents were specified, the returned field will be an empty cell array.

This function has been tested with SNC Profiler version 3.3.1 and .prm version 25. Note, there are additional fields in SNC .prm files that are not currently imported by this function. Additional fields can be added using the modular `search` variable, declared within this function. Refer to the documentation within the source code for more information.

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
data = ParseSNCprm(path, names)
```

### Example

```matlab
% Load SNC Profiler data from one file
path = '/path/to/files/';
names = 'Head1_G90_27p3.prm';
data = ParseSNCprm(path, names);
```

### Input Arguments

| Variable | Type | Description |
|----------|------|-------------|

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|