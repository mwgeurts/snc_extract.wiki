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
| names | string<br>cell&nbsp;array&nbsp;of&nbsp;strings | The filenames(s) to be loaded within the path |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| data | structure | Contents of Sun Nuclear Profiler ASCII .txt file parsed into a MATLAB structure |

The following structure fields are included in `data`, where _n_ is the number of profiles stored in the ASCII file:

| Field | Type | Description |
|-------|------|-------------|
| filenames| _n_x&nbsp;1&nbsp;cell&nbsp;array| Strings containing the filenames loaded |
| timestamp | _n_ x 1 array | Date and time that the file was saved, as integers |
| description | _n_ x 1 cell array | Strings containing the descriptions |
| institution | _n_ x 1 cell array | Strings containing the institution |
| version| _n_ x 1 cell array | Strings containing the software version |
| mroom | _n_ x 1 cell array | Strings containing the room |
| mtype | _n_ x 1 cell array | Strings containing the machine type |
| mmodel | _n_ x 1 cell array | Strings containing the machine model |
| mserial | _n_ x 1 cell array | Strings containing the machine S/N |
| mbeamtype | _n_ x 1 cell array | Strings containing the beam type |
| menergy | _n_ x 1 cell array | Strings containing the beam energy |
| wangle | _n_ x 1 array | Wedge angles, in deg |
| wtype | _n_ x 1 cell array | Strings containing the wedge type |
| mangle | _n_ x 1 array | Gantry angles, in deg |
| cangle | _n_ x 1 array | Collimator angles, in deg |
| cleft | _n_ x 1 array | Collimator left values, in cm |
| cright | _n_ x 1 array | collimator right values, in cm |
| ctop | _n_ x 1 array | Collimator top values, in cm |
| cbottom | _n_ x 1 array | Collimator bottom values, in cm |
| mrate | _n_ x 1 array | Dose rates, in MU/min |
| mdose | _n_ x 1 array | Dose delivered, in MU |
| dorientation | _n_ x 1 cell array | Strings containing the detector orientation |
| dssd | _n_ x 1 array | SSDs, in cm |
| dcal | _n_ x 1 cell array | Strings containing the calibration files |
| dmodel | _n_ x 1 cell array | Strings containing the detector model |
| dserial | _n_ x 1 cell array | Strings containing the detector serial number |
| drev | _n_ x 1 cell array | Strings containing the detector revision |
| dfirmware | _n_ x 1 cell array | Strings containing the detector firmware |
| dmode | _n_ x 1 cell array | Strings containing the measurement mode |
| dgain | _n_ x 1 array | Detector gains |
| dinterval | _n_ x 1 array | Collection interval, in ms |
| cax | _n_ x 1 array | CAX/Normalized dose values, in cGy |
| datatype | string | The measurement data type |
| tics | _n_ x 1 array | Timer tics, in microseconds |
| xdata | _n_ + 1 x _m_ array | X axis data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each measurement |
| ydata | _n_ + 1 x _m_ array | Y axis data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each measurement |
| pdiag | _n_ + 1 x _m_ array | Positive diagonal data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each measurement |
| ndiag | _n_ + 1 x _m_ array | Negative diagonal data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each measurement |