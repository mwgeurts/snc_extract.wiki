`ParseSNCtxt()` extracts data from a SNC Profiler or ArcCheck ASCII File Export text file and returns the data returned as a MATLAB structure. See below for a full list of the structure fields returned. 

If a given field is not found, this function will gracefully ignore it and the returned structure will not contain the field. If the field is found but no contents were specified, the returned field will be an empty cell array.

This function has been tested with SNC Profiler version 3.3.1. Note, there are additional fields in SNC ASCII text files that are not currently imported by this function.  Additional fields can be added using the modular search variable, declared within this function. Refer to the documentation within the source code for more information.

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments (Profiler)](#output-arguments-profiler)
* [Output Arguments (ArcCHECK)](#output-arguments-arccheck)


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
| varargin | name/value pairs | optional name/value pairs `Type` and `Progress`. If `Type` is not specified the function will attempt to recognize it). `Type` can be `PROFILER` or `ARCCHECK`. `Progress` is a boolean, and will determine whether or not to display the progress bar. |

### Output Arguments (Profiler)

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
| xdata | _n_+1 x _m_ array | X axis data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each measurement |
| ydata | _n_+1 x _m_ array | Y axis data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each measurement |
| pdiag | _n_+1 x _m_ array | Positive diagonal data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each measurement |
| ndiag | _n_+1 x _m_ array | Negative diagonal data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each measurement |

### Output Arguments (ArcCHECK)

| Variable | Type | Description |
|----------|------|-------------|
| data | structure | Contents of Sun Nuclear Profiler ASCII .txt file parsed into a MATLAB structure |

The following structure fields are included in `data`. Arrays have dimensions equal to the `rows` x `cols` fields.

| Field | Type | Description |
|-------|------|-------------|
| filename | string | original saved filename |
| dvendor | string | detector vendor (Sun Nuclear) |
| dmodel | string | detector model |
| dfirmware | string | detector firmware |
| drev | string | detector revision |
| dtype | string | diode type |
| temp| array | ArcCheck measured temperatures, in C |
| tilt| float | measured inclinometer tilt, in deg |
| rot | float | measured inclinometer rotation, in deg |
| dthreshold | float | background threshold, in percent |
| dplugdose | float | measured dose (in Gy) to central cavity, if provided |
| timestamp | int | date and time measurement was acquired, as a MATLAB `datetime` integer |
| dserial | string | detector serial number |
| doverrange | boolean | flag indicating whether measurement over range errors were encountered during measurement |
| dcal | string | calibration file |
| dosecal | float | absolute reference diode dose calibration, in Gy per count |
| dcalinfo | string | dose calibration conditions |
| dcaliddc | string | calibration IDDC code |
| totaltime | float | total time between start/stop, in msec |
| dorientation | string | ArcCHECK orientation |
| rows | float | number of rows in measurement array |
| cols | float | number of columns in measurement array |
| caxx | float | shift on X axis as defined by the software setting |
| caxy | float | shift on Y axis as defined by the software setting |
| dqa | string | for future use |
| shiftx | float | phantom X shift, in mm |
| shifty | float | phantom Y shift, in mm |
| shiftz | float | phantom Z shift, in mm |
| rotx | float | phantom X rotation, in deg |
| roty | float | phantom Y rotation, in deg |
| rotz | float | phantom Z rotation, in deg |
| mtype | string | machine type |
| menergy | string | machine energy |
| dplug | boolean | whether plug was present for acquisition |
| angular | boolean | whether angular correction was applied |
| fieldsize | boolean | whether field size correction was applied |
| hetero | boolean | whether heterogeneity correction was applied |
| background | array | background counts (counts per millisecond) |
| calfactors | array | calibration factors, normalized to CAX = 1 |
| offset | array | offset counts |
| rawcounts | array | raw counts (total counts over the duration of the measurement) |
| corrcounts | array | corrected counts are derived from raw counts by applying background subtraction, array calibration factors, and other corrections, as applicable |
| dosecounts | array | corrected counts mulitpied by calibration factor |
| flags | array | bit flags for each detector, contains diagnostics and other low-level information used by the software |
| interpolated | array | relative interpolated data |
| doseinterp | array | absolute dose including interpolated points |