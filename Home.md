The Sun Nuclear Data Extraction Tools are a compilation of functions that extract data from [Sun Nuclear](http://www.sunnuclear.com) application and detection system exported files into MATLAB structures and arrays, including the SNC ArcCHECK&reg; and IC Profiler&#8482; systems.  These tools are used in various applications, including [viewray_mlc](https://github.com/mwgeurts/viewray_mlc), [viewray_fielduniformity](https://github.com/mwgeurts/viewray_fielduniformity), [viewray_radiso](https://github.com/mwgeurts/viewray_radiso), and [water_tank](https://github.com/mwgeurts/water_tank).

ArcCHECK and IC Profiler are trademarks of Sun Nuclear Corporation. MATLAB is a registered trademark of MathWorks Inc.

## Guided Tour

The following wiki pages contain additional information about this application.  Additional documentation can be found within the source code.

* [[Computational Methods]]: here you will find details on the algorithms and methods used by these functions 
* [[Installation and Use]]: details instructions on how to install these tools
 * [[ParseSNCacm]]: provides information on how to use the `ParseSNCacm()` function to extract results from Sun Nuclear ArcCHECK .acm files
 * [[ParseSNCprm]]: provides information on how to use the `ParseSNCprm()` function to extract results from Sun Nuclear Profiler .prm files
 * [[ParseSNCtxt]]: provides information on how to use the `ParseSNCtxt()` function to extract results from Sun Nuclear Profiler ASCII .txt files
 * [[ParseSNCxml]]: provides information on how to use the `ParseSNCxml()` function to extract results from Sun Nuclear Water Tank .xml files
 * [[LoadProfilerDICOMReference]]: provides information on how to use `LoadProfilerDICOMReference()` to extract reference profiles for Sun Nuclear Profiler data from planar DICOM RT Dose files
 * [[AnalyzeProfilerFields]]: provides information on how to use `AnalyzeProfilerFields()` to compare Sun Nuclear Profiler data (parsed using `ParseSNCprm()` or `ParseSNCtxt()`) to reference profiles (extracted from `LoadProfilerDICOMReference()`)
 * [[AnalyzeACFields]]: provides information on how to use `AnalyzeACFields()` to extract individual fields from Sun Nuclear ArcCHECK data (parsed using `ParseSNCacm()`) and compute FWHM-defined centers
 * [[CompareACDose]]: compares measured dose from ArcCHECK file exports to matching reference doses file and computes agreement statistics, such as Gamma pass rate
* [[Troubleshooting]]: describes how to use the `Event()` function to troubleshoot and provides solutions to common problems encountered using these functions