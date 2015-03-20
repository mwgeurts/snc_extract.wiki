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
| path | string | The path to the Sun Nuclear ArcCHECK .acm files |
| names | string or cell array of strings | The filenames(s) to be loaded within the path |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| data | structure | Contents of Sun Nuclear ArcCheck .acm file parsed into a MATLAB structure |

The following structure fields are included in `data`:

| Field | Type | Description |
|----------|------|-------------|
| filerev | string | The file revision letter |
| filename | string | The original filename |
| timestamp | integer | date and time .acm file was saved |
| institution | string | The institution name |
| dcal | string | The calibration file name |
| version | string | The SNC software version |
| dorientation | string | The ArcCHECK orientation |
| dssd | double | SSD, in cm |
| shiftx | double | phantom X shift, in mm |
| shifty | double | phantom Y shift, in mm |
| shiftz | double | phantom Z shift, in mm |
| rotx | double | phantom X rotation, in deg |
| roty | double | phantom Y rotation, in deg |
| rotz | double | phantom Z rotation, in deg |
| dmodel | string | The detector model |
| dserial | string | The detector serial number |
| dfirmware | string | The detector firmware revision number |
| dinterval | double | collection interval, in ms |
| dthreshold | double | background threshold, in percent |
| dplug | string | Whether plug was present for acquisition |
| dplugdose | double | measured dose (in Gy) to central cavity, if provided |
| mroom | string | The treatment room |
| mtype | string | The machine type |
| mmodel | string | The machine model |
| mserial | string | The machine serial number |
| temp | 3&nbsp;x&nbsp;1 array | ArcCheck measured temperatures, in &deg;C |
| tilt | double | measured inclinometer tilt, in deg |
| rot | double | measured inclinometer rotation, in deg |
| dtype | string | Diode type |
| dosecal | double | absolute reference diode dose calibration, in Gy per count |
| caltemp | double | temperature during calibration, in C |
| tics | integer | number of intervals/tics measured |
| backgrounds | integer | number of background measurements collected |
| totaltime | integer | total time between start/stop, in msec |
| beamtime  | integer |total time where beam was measured, in msec |
| z | _n_ x 1 array | Detector spatial Z coordinates, in cm |
| x | _n_ x 1 array | Detector spatial X coordinates, in cm |
| y | _n_ x 1 array | Detector spatial Y coordinates, in cm |
| theta | _n_ x 1 array | Detector spatial cylindrical coordinate, in radians |
| background | _n_ x 1 array | Detector measured background, in counts/msec |
| calibration | _n_ x 1 array | Detector relative calibration |
| data | _n_ x _m_ array | Measured detector data |