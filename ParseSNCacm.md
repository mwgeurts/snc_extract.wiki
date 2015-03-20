`ParseSNCacm()` extracts data from a SNC ArcCHECK movie file (.acm) and returns the contents of the file as a MATLAB structure.  See below for a full list of the structure fields returned.  This function will display aprogress bar while it loads (unless MATLAB was executed with the `-nodisplay`, `-nodesktop`, or `-noFigureWindows` flags).

The second input parameter can either contain one or multiple files.  If multiple files are selected, the returned data is a concatenation of all measured profiles.  However, only the header data (array calibration, background, ignore flags, etc) for the last file is returned.

If a given field is not found, this function will gracefully ingore it and the returned structure will not contain the field. If the field is found but no contents were specified, the returned field will be an empty cell array.

This function has been tested with SNC Patient version 6.2.3 and .acm file rev C. Note, there are additional fields in SNC .acm files that are not currently imported by this function. Additional fields can be added using the modular `search` variable, declared within this function. Refer to the documentation within the source code for more information.

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
data = ParseSNCacm(path, names)
```

### Example

```matlab
% Load SNC ArcCHECK data from two files
path = '/path/to/files/';
names = {'Head2_G90_to_G270_10deg.acm', 'Head3_G270_to_G90_10deg.acm'};
data = ParseSNCacm(path, names);

% Compute relative beam on fraction for measurement
fraction = data.beamtime / data.totaltime;
```

### Input Arguments

| Variable | Type | Description |
|----------|------|-------------|

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|