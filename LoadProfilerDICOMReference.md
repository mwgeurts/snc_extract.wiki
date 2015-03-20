`LoadProfilerDICOMReference()` reads in a list of 2D DICOM RT Dose files (file names with path) and extracts profiles along the locations of the SNC Profiler axes (X, Y, and positive/negative diagonals).  The profiles are returned as a structure that is compatible with AnalyzeProfilerFields (refer to the documentation in the README for more information on how reference data can be used by this function).  It is also possible to include an angle as the second argument to extract the profiles along rotated coordinates. For example, including 90 will extract reference profiles rotated by 90 degrees (for cases where the Profiler is rotated relative to IEC coordinates).

This function uses MATLAB's `dicominfo()` and `dicomread()` functions to extract the file contents of input file.  This function assumes that the Profiler is aligned with the Y axis along the DICOM Y axis and the X axis along with DICOM X axis.

If the voxel sizes or start coordinates differ when loading multiple files, this function will resample all datasets to the resolution and frame of reference of the first set provided. 

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
refdata = LoadProfilerDICOMReference(files)
refdata = LoadProfilerDICOMReference(files, rot)
```

### Example

```matlab
% Load two DICOM reference profiles
refdata = LoadProfilerDICOMReference({...
    'AP_27P3X27P3_PlaneDose_Vertical_Isocenter.dcm', ...
    'AP_10P5X10P5_PlaneDose_Vertical_Isocenter.dcm'});

% Load two DICOM reference profiles, this time rotating by 90 degrees
refdata = LoadProfilerDICOMReference({...
    'AP_27P3X27P3_PlaneDose_Vertical_Isocenter.dcm', ...
    'AP_10P5X10P5_PlaneDose_Vertical_Isocenter.dcm'}, 90);
```

### Input Arguments

| Variable | Type | Description |
|----------|------|-------------|
| files | _n_&nbsp;x&nbsp;1&nbsp;cell&nbsp;array | Strings containing the full path and file name of each DICOM RT Dose file to be loaded |
| rot | double | Number of degrees to rotate the reference profiles |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| xdata | _n_&nbsp;x&nbsp;m&nbsp;array | X axis data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each input |
| ydata | _n_&nbsp;x&nbsp;m&nbsp;array | Y axis data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each input |
| pdiag | _n_&nbsp;x&nbsp;m&nbsp;array | Positive diagonal data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each input |
| ndiag | _n_&nbsp;x&nbsp;m&nbsp;array | Negative diagonal data, where column one is the position (in cm), and columns 2:_n_+1 are the data for each input |