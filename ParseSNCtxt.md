`ParseSNCtxt()` extracts data from a SNC Profiler ASCII File Export text file and returns the data returned as a MATLAB structure. See below for a full list of the structure fields returned.  This function will display a progress bar while it loads (unless MATLAB was executed with the `-nodisplay`, `-nodesktop`, or `-noFigureWindows` flags). Where indicated, returned arrays have a length equal to the number of profiles in the text file.  If a given field is not found, this function will gracefully ingore it and the returned structure will not contain the field. If the field is found but no contents were specified, the returned field will be an empty cell array.

This function has been tested with SNC Profiler version 3.3.1. Note, there are additional fields in SNC ASCII text files that are not currently imported by this function.  Additional fields can be added using the modular `search` variable, declared within this function. Refer to the documentation within the source code for more information.

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
data = ParseSNCtxt(path, names)
```

### Example

```matlab
% Load SNC ASCII data
path = '/path/to/files/';
name = 'Head1_G0.txt';
data = ParseSNCtxt(path, name);

% Plot Y axis profiles
figure;
hold on;
for i = 2:length(data.ydata)
plot(data.ydata{1}, data.ydata{i} * data.cax(i-1));
end
hold off;
```

### Input Arguments

| Variable | Type | Description |
|----------|------|-------------|
| path | string | The path to the Sun Nuclear Profiler ASCII .txt files |
| names | string<br>cell array of strings | The filenames(s) to be loaded within the path |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| data | structure | Contents of Sun Nuclear Profiler ASCII .txt file parsed into a MATLAB structure |

The following structure fields are included in `data`:

| Field | Type | Description |
|-------|------|-------------|