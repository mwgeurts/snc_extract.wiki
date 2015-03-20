`AnalyzeACFields()` reads in an ArcCHECK data structure (created via `ParseSNCacm()`), identifies individual fields, and computes the FWHM-defined center of each field (in cylindrical coordinates).   Each field detector data is interpolated to a 2D cylindrical frame. The results are returned as a MATLAB structure.

This function will display a progress bar while it loads (unless MATLAB was executed with the `-nodisplay`, `-nodesktop`, or `-noFigureWindows` flags).

This structure uses a cylindrical coordinate system to define ArcCHECK data, where Y is positioned along the central long axis of the ArcCHECK and theta is the angle (in degrees) from 0, where 0 is the ArcCHECK zero position (typically positioned in the positive IEC-Z direction)

This function has been tested with SNC Patient version 6.2.3 and .acm file rev C. 

When computing the 2D cylindrical frame, the MATLAB `scatteredInterpolant` class is used with a bilinear method.  When computing the FWHM-defined edges, splines-based interpolation is applied.

## Contents

* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Syntax

```matlab
results = AnalyzeACFields(data)
results = AnalyzeACFields(data, angle)
```

### Example

```matlab
% Load SNC ArcCHECK data from one file
path = '/path/to/files/';
names = 'Head3_G270_to_G90_10deg.acm';
data = ParseSNCacm(path, names);

% Analyze ArcCHECK data
results = AnalyzeACFields(data);

% Loop through frames, plotting result
figure;
for i = 1:size(results.frames, 3)

    % Plot frame
    imagesc(circshift(results.frames(:,:,i), -180, 2));
    set(gca,'XTick', 1:30:361);
    set(gca,'XTickLabel', -180:30:180);
    xlabel('ArcCHECK Angle (deg)');
    set(gca,'YTick', 1:20:201);
    set(gca,'YTickLabel', 10:-2:-10);
    ylabel('ArcCHECK Y (cm)');
    title(sprintf('Frame %i', i));

    % Update plot and pause temporarily
    drawnow;
    pause(0.1);
end
```

### Input Arguments

| Variable | Type | Description |
|----------|------|-------------|
| data | structure | Sun Nuclear ArcCheck data returned either by `ParseSNCacm()` (see the documentation for this function for more information on the fields required) |
| roll | double | Angle (in degrees) to offset the measured angles, to account for ArcCheck roll. If not provided, no roll correction is applied |

### Output Arguments

| Variable | Type | Description |
|----------|------|-------------|
| results | structure | Structure containing data and statistics for each individual field identified in the Sun Nuclear ArcCHECK .acm data |

The following structure fields are included in the return variable `results`:

| Field | Type | Description |
|-------|------|-------------|
| detectors | 1386&nbsp;x&nbsp;_n_&nbsp;array | Detector data, corrected for background, relative calibration, and absolute calibration (in Gy) |
| itheta | 360&nbsp;x&nbsp;201&nbsp;array | Meshgrid of theta values |
| iY | 360 x 201 array | Meshgrid of y values |
| frames | 360 x 201 x _n_ array | Interpolated cylindrical map (theta x Y) of measured dose (in Gy) for each of _n_ fields |
| alpha | 2 x _n_ array | Entrance (first column) and exit (second column) FWHM-defined profile center theta values (in degrees). Note, if profile edges cannot be found for a given profile, the alpha and beta values will be zero. |
| beta | 2 x _n_ array | Entrance (first column) and exit (second column) FWHM-defined profile center Y axis values (in cm) |