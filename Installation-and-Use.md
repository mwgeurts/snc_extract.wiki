The following sections provide instructions on installing and configuring the Sun Nuclear Data Extraction Tools for MATLAB.  Instructions for using each function can be found under the [[ParseSNCacm]], [[ParseSNCprm]], [[ParseSNCtxt]], [[LoadProfilerDICOMReference]], [[AnalyzeProfilerFields]], and [[AnalyzeACFields]] pages.

## Contents

* [Installation](#installation)
* [Compatibility](#compatibility)
* [Requirements](#requirements)

## Installation 

To install the Sun Nuclear Data Extraction Tools, copy all MATLAB .m files from this repository into your MATLAB path.  If installing as a submodule into another git repository, execute `git submodule add https://github.com/mwgeurts/snc_extract`.

## Compatibility

The Sun Nuclear Data Extraction Tools have been validated with SNC Patient version 6.2.3 and SNC Profiler version 3.3.1.  See [[Unit Testing]] for system configuration details on which these functions were validated.

## Requirements

`AnalyzeProfilerFields()` requires the Statistics Toolbox.

The Parallel Computing toolbox and a CUDA-compatible GPU are required to run GPU based interpolation during Gamma computation. CPU interpolation is automatically supported if not present. Parallel execution of 1-D interpolation using GPU was introduced in MATLAB R2013a, 2-D interpolation in R2013b, and 3-D interpolation in R2014a.

To test whether the Parallel Computing toolbox is installed and your GPU device is compatible, execute `gpuDevice(1)` in MATLAB. If successful, the response should be a CUDADevice object.