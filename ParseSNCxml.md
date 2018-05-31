`ParseSNCxml` reads in SNC 3D SCANNER Water Tank XML exported data files and creates a MATLAB structure of the results. The scan data is stored under the structure field `data.Scans{i}.Layers{j}.Readings`, with columns for each numerical value of the `<ScanReading>` tag (Reading ID, Sequence, X, Y, Z, Depth, Seconds, Charge, Current, and RelativeDose). If multiple files are provided, the `Scans` array is concatenated sequentially.

Generally speaking, each MATLAB structure field follows the name/value of each `<p>` tag in the file. In order to improve efficiency, I have removed some of the nested containers by storing their values in the higher level structure (this reduces the number of levels in the structure and makes it overall easier to navigate and find things). I've also made certain assumptions about the order of certain tag groups (X/Y/Z/etc.) in order to improve the efficiency of this function.

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
data = ParseSNCxml(path, names)
```

### Example

```matlab
% Load SNC Profiler data from one file
path = '/path/to/files/';
names = '6MVopen10x10.xml';
data = ParseSNCxml(path, names);
```

### Input Arguments

| Variable | Type | Description |
|----------|------|-------------|
| path | string | The path to the Sun Nuclear Profiler .xml files |
| names | string<br>cell array of strings | The filenames(s) to be loaded within the path |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| data | structure | Contents of Sun Nuclear Profiler .xml file parsed into a MATLAB structure |

Below is a hierarchical depiction of the MATLAB structure:

```
data.RadiationDevices (cell array)
   data.RadiationDevices.Energies (cell array)
   data.RadiationDevices.Fields (cell array)
data.Scans (cell array)
   data.Scans.Layers (cell array)
       data.Scans.Layers.Readings (table)
   data.Scans.FieldSize (structure)
   data.Scans.Electrometer (structure)
   data.Scans.Detectors (structure)
       data.Scans.Detectors.Field (structure)
       data.Scans.Detectors.Reference (structure)
   data.Scans.Background (structure)
       data.Scans.Detectors.Field (structure)
       data.Scans.Detectors.Reference (structure)
   data.Scans.Collimation (structure)
   data.Scans.Points (structure)
   data.Scans.MeasurementMode (structure)
data.version (double)
data.exported (MATLAB datenum)
data.nodes (cell array of strings)
```