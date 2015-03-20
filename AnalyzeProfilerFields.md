`AnalyzeProfilerFields()` reads in a data structure (created via `ParseSNCprm()` or `ParseSNCtxt()`) and computes statistics for each field.  If multiple frames are detected when analyzing time-dependent ParseSNCprm data (indicated by gaps in time between measurements), each frame will be separated out and statistics will be computed independently.  The various statistics are returned as a MATLAB structure.

This function may be executed with a second input argument containing one or more reference profiles for each axis (xdata, ydata, pdiag, ndiag). If provided, additional statistics (such as Gamma comparisons) will be computed. If only one reference profile is provided, but multiple measured profiles are provided, the same reference profile will be applied to each measured profile. If multiple reference profiles are provided, the closest matching reference profile to the measured frame will be selected (using a correlation coefficient).

If reference data is provided, a second structure can also be returned by this function containing the same fields (and array sizes) as the first results array, but containing the statistics for the reference profile. This function will display a progress bar while it computes Gamma (unless MATLAB was executed with the `-nodisplay`, `-nodesktop`, or `-noFigureWindows` flags).

Finally, when correcting for ignored detectors or computing profile differences or gamma (which requires uniformly spaced data), interpolation may be required.  In these instances, spline-based interpolation is used.

This function has been tested with SNC Profiler version 3.3.1 and .prm version 25. 

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
results = AnalyzeProfilerFields(data)
[results, refresults] = AnalyzeProfilerFields(data, refdata)
[...] = AnalyzeProfilerFields(..., method)
```

### Example

```matlab
% Load SNC Profiler data from one file
path = '/path/to/files/';
name = 'Head1_27p3.prm';
data = ParseSNCprm(path, name);

% Compute statistics on Profiler data (without normalization)
results = AnalyzeProfilerFields(data, 'none');

% Load reference profiles from a DICOM dose file
refdata = LoadProfilerDICOMReference(...
'AP_27P3X27P3_PlaneDose_Vertical_Isocenter.dcm');

% Set Gamma criteria
refdata.abs = 2;    % percent
refdata.dta = 0.1;  % cm
refdata.local = 0;  % perform global analysis

% Compute statistics again, this time comparing to reference criteria
% and normalizing profiles to Profiler center
[results, refresults] = AnalyzeProfilerFields(data, refdata, 'center');

% Plot X axis Gamma index
figure;
subplot(2,2,1);
hold on;
plot(results.xdata(1,:), results.xdata(2,:));
plot(refresults.xdata(1,:), refresults.xdata(2,:));
plot(results.xgamma(1,:), results.xgamma(2,:));
hold off;
title(sprintf('xgamma (%0.1f%%/%0.1f cm)', refdata.abs, refdata.dta));
xlabel('x axis (cm)');

% Plot Y axis Gamma index
subplot(2,2,2);
hold on;
plot(results.ydata(1,:), results.ydata(2,:));
plot(refresults.ydata(1,:), refresults.ydata(2,:));
plot(results.ygamma(1,:), results.ygamma(2,:));
hold off;
title(sprintf('ygamma (%0.1f%%/%0.1f cm)', refdata.abs, refdata.dta));
xlabel('y axis (cm)');

% Plot positive diagonal axis Gamma index
subplot(2,2,3);
hold on;
plot(results.pdiag(1,:), results.pdiag(2,:));
plot(refresults.pdiag(1,:), refresults.pdiag(2,:));
plot(results.pgamma(1,:), results.pgamma(2,:));
hold off;
title(sprintf('pgamma (%0.1f%%/%0.1f cm)', refdata.abs, refdata.dta));
xlabel('positive diagonal (cm)');

% Plot negative diagonal axis Gamma index
subplot(2,2,4);
hold on;
plot(results.ndiag(1,:), results.ndiag(2,:));
plot(refresults.ndiag(1,:), refresults.ndiag(2,:));
plot(results.ngamma(1,:), results.ngamma(2,:));
hold off;
title(sprintf('ngamma (%0.1f%%/%0.1f cm)', refdata.abs, refdata.dta));
xlabel('negative diagonal (cm)');
```

### Input Arguments

| Variable | Type | Description |
|----------|------|-------------|
| data | structure | Return variable either from `ParseSNCprm()` or `ParseSNCtxt()` (see the documentation for these functions for more information on the fields contained) |
| refdata | structure | Reference profile data containing _r_ profiles. The following structure fields can be incuded: `xdata` (2 x _r_+1 array), `ydata` (2 x _r_+1 array), `pdiag` (2 x _r_+1 array), and `ndiag` (2 x _r_+1 array). To compute Gamma, this structure must also include the fields `abs` (absolute gamma criterion), `dta` (distance to agreement, in the same units), and `local` (flag indicating whether to perform local or global Gamma comparison). |
| method | string | Flag indicating whether or not to normalize profiles when processing. Can be 'none', 'max', or 'center'.  If omitted, 'none' is assumed.  |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| results | structure | Structure containing statistics computed for each field in `data` |
| refresults | structure | Structure containing statistics computed for each matching reference field in `refdata` |

The following structure fields are returned in `results` and `refresults`:

| Field | Type | Description |
|-------|------|-------------|
| xdata | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Background/ignore flag/calibration corrected X axis data, where column one is the position (in cm), and columns 2:_n_+1 are the dose for each frame/profile (in Gy) |
| ydata | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Background/ignore flag/calibration corrected Y axis data, where column one is the position (in cm), and columns 2:_n_+1 are the dose for each frame/profile (in Gy) |
| pdiag | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Background/ignore flag/calibration corrected positive diagonal axis data, where column one is the position (in cm), and columns 2:_n_+1 are the dose for each frame/profile (in Gy) |
| ndiag | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Background/ignore flag/calibration corrected negative diagonal axis data, where column one is the position (in cm), and columns 2:_n_+1 are the dose for each frame/profile (in Gy) |
| tdata | 2&nbsp;x&nbsp;_p_&nbsp;array | Time-dependent detector channel data, where column one is the absolute time and column two is the differential central channel response. If time dependent data is not available (i.e. `ParseSNCtxt()` data), this field is not returned. |
| xfwhm | _n_&nbsp;x&nbsp;1&nbsp;array | X axis Full Width at Half Maximum(s) for each field. Note, if profile edges cannot be found for a given profile, the FWHM and edges values will be zero. |
| xedges | _n_&nbsp;x&nbsp;2&nbsp;array | Left and right FWHM-defined X axis field edges |
| yfwhm | _n_&nbsp;x&nbsp;1&nbsp;array | Y axis Full Width at Half Maximum(s) for each field |
| yedges | _n_&nbsp;x&nbsp;2&nbsp;array | Left and right FWHM-defined Y axis field edges |
| pfwhm | _n_&nbsp;x&nbsp;1&nbsp;array | Positive diagonal axis Full Width at Half Maximum(s) for each field |
| pedges: | _n_&nbsp;x&nbsp;2&nbsp;array | Left and right FWHM-defined positive diagonal axis field edges |
| nfwhm | _n_&nbsp;x&nbsp;1&nbsp;array | Negative diagonal axis Full Width at Half Maximum(s) for each field |
| nedges | _n_&nbsp;x&nbsp;2&nbsp;array | Left and right FWHM-defined negative diagonal axis field edges |
| xflat | _n_&nbsp;x&nbsp;1&nbsp;array | Central 80% flatness for X axis profiles |
| xsym | _n_&nbsp;x&nbsp;1&nbsp;array | Areal symmetry for X axis profiles |
| yflat | _n_&nbsp;x&nbsp;1&nbsp;array | Central 80% flatness for Y axis profiles |
| ysym | _n_&nbsp;x&nbsp;1&nbsp;array | Areal symmetry for Y axis profiles |
| pflat | _n_&nbsp;x&nbsp;1&nbsp;array | Central 80% flatness for positive diagonal profiles |
| psym | _n_&nbsp;x&nbsp;1&nbsp;array | Areal symmetry for positive diagonal profiles |
| nflat | _n_&nbsp;x&nbsp;1&nbsp;array | Central 80% flatness for negative diagonal profiles |
| nsym: | _n_&nbsp;x&nbsp;1&nbsp;array | Areal symmetry for negative diagonal profiles |

The following additional structure fields are returned in `results` if `refdata` was provided and `nargout` is 2:

| Field | Type | Description |
|-------|------|-------------|
| ref  | _n_&nbsp;x&nbsp;1&nbsp;array | Index of which reference profile from `refdata` was matched to each profile in `data` |
| corr | 4&nbsp;x&nbsp;_n_&nbsp;x&nbsp;_r_&nbsp;array | Correlation coefficient between each of _n_ `data` profiles, _r_ `refdata` reference profiles, and axis (x, y, positive, negative) |
| xdiff | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | X axis differences, where column one is the position (in cm), and columns 2:_n_+1 are the abs differences |
| ydiff | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Y axis differences, where column one is the position (in cm), and columns 2:_n_+1 are the abs differences |
| pdiff | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Positive diagonal differences, where column one is the position (in cm), and columns 2:_n_+1 are the abs differences |
| ndiff | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Negative diagonal differences, where column one is the position (in cm), and columns 2:_n_+1 are the abs differences |
| xgamma | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | X axis Gamma values, where column one is the position (in cm), and columns 2:_n_+1 are the Gamma indices |
| ygamma | _n_&nbsp;+&nbsp;1&nbsp;x_m_&nbsp;array | Y axis Gamma values, where column one is the position (in cm), and columns 2:_n_+1 are the Gamma indices |
| pgamma  | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Positive diagonal Gamma values, where column one is the position (in cm), and columns 2:_n_+1 are the Gamma indices |
| ngamma | _n_&nbsp;+&nbsp;1&nbsp;x&nbsp;_m_&nbsp;array | Negative diagonal Gamma values, where column one is the position (in cm), and columns 2:_n_+1 are the Gamma indices |