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
| path | string | The path to the Sun Nuclear Profiler .prm files |
| names | string<br>cell array of strings | The filenames(s) to be loaded within the path |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| data | structure | Contents of Sun Nuclear Profiler .prm file parsed into a MATLAB structure |

The following structure fields are included in `data`:

| Field | Type | Description |
|-------|------|-------------|
| filerev | string | The file revision letter |
| filename | string | The original filename |
| timestamp | integer | date and time .prm file was saved |
| description | string | The SNC description |
| institution | string  | The institution |
| dcal | string | The calibration file name |
| version | string | The SNC software version |
| dorientation | string | The detector orientation |
| dssd | double | SSD, in cm |
| dmodel | string | The detector model |
| dserial | string | The detector serial number |
| dfirmware | string | The detector firmware |
| dgain | double | gain |
| dmode | string | The measurement mode |
| dinterval | integer | collection interval, in ms |
| mroom | string | The machine room |
| mtype | string | The machine type |
| mmodel | string | The machine model |
| mserial | string | The machine S/N |
| mbeamtype | string | The beam type |
| collimator | 4&nbsp;x&nbsp;1&nbsp;array | Collimator values (left, right, top, bottom) in cm |
| wangle | double | wedge angle |
| mrate | double | array containing the dose rate, in MU/min |
| mdose | double | containing the dose delivered, in MU |
| mangle  | double | The gantry angle |
| cangle | double | The collimator angle |
| caltemp | double | calibration temperature, in C |
| bpmpbt | 3 x 1 array | Bp, Mp, and Bt calibration values |
| dosecal | double | absolute reference chamber dose calibration, in Gy per count |
| gain0 | 4 x 1 array | Gain ratios for amp 0 |
| gain1 | 4 x 1 array | Gain ratios for amp 1 |
| gain2 | 4 x 1 array | Gain ratios for amp 2 |
| gain3 | 4 x 1 array | Gain ratios for amp 3 |
| gain4 | 4 x 1 array | Gain ratios for amp 4 |
| gain5 | 4 x 1 array | Gain ratios for amp 5 |
| gain6 | 4 x 1 array | Gain ratios for amp 6 |
| us1 | 2 x 1 array | (dist, mv) of ultrasonic point 1 calibration |
| us2 | 2 x 1 array | (dist, mv) of ultrasonic point 2 calibration |
| totaltime | double | total time between start/stop, in sec |
| pulsestats | 4 x 1 array | Pulse statistics (idle, mmt, idle dur, mmt dur) |
| num | 6 x 1 array | Number of detectors (X, Y, PD, ND, Ref, Z) |
| detspacing | double | detector spacing, in cm |
| background | _n_ x 1 array | Detector measured background, in counts/timetic |
| calibration | _n_ x 1 array | Detector relative calibration |
| ignore | _n_ x 1 array | Detector ignore flags |
| data | _n_ x _m_ array | Measured detector data |