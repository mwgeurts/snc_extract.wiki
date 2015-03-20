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

```

### Example

```matlab


```

### Input Arguments

| Variable | Type | Description |
|----------|------|-------------|

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|