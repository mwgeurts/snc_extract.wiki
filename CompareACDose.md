`AnalyzeACDose` compares measured dose from ArcCHECK file exports (either .acm or .txt) to matching reference doses file and computes agreement statistics, including gamma pass rate using the provided Gamma criteria. 

The tool accepts two primary inputs; a folder containing the measurement files, and a second folder containing the reference DICOM RTPLAN and RTDOSE files. The tool will scan each folder, and attempt to match the DICOM RT patient name/ID and plan name to the measurement file name. If a match is found, the tool will run the comparison and store the results in the Plans field of the returned structure.

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
data = CompareACDose(meas, tps, [], 'Name', 'value', ...)
```

### Example

```matlab
% Define folder containing ArCHECK measurements
meas = '~/Documents/QA Systems/ArcCHECK/Tomo Measurement Example/';

% Define folder containing reference dose (can be the same folder)
tps = '~/Documents/QA Systems/ArcCHECK/Tomo Measurement Example/';

% Execute evaluation using default criteria
results = CompareACDose(meas, tps)

% Execute evaluation, using folders above and 2%/2mm criteria
results = CompareACDose(meas, tps, [], 'GammaAbs', 2, 'GammaDTA', 2);
```

### Input Arguments

As part of the analysis, this function accepts a Name/Value configuration option `PlanClasses` with an n x 2 cell array of Plan class names and associated case insensitive regular expressions to match to the Plan name. If provided, the function will attempt to categorize each measurement into a Plan class, then compare each Plan type. Note, each Plan is only matched to the first class that matches the `regexp`.

| Variable | Type | Description |
|----------|------|-------------|
| meas | string | The path to the Sun Nuclear ArcCHECK .acm or .txt files |
| tps | string | The path to the reference DICOM RT Plan and Dose files |
| varargin{4:nargin} | Name/Value pairs | Name/Value pairs of analysis criteria, such as reference dose mode 'RefDose' or Gamma settings ('GammaAbs', 'GammaDTA','GammaRange'). See below for a full list of options. A plan class cell array can also be provided using 'PlanClasses', as described above. |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| results | structure | MATLAB structure of analysis results |

