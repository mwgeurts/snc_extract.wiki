The following sections demonstrate the algorithms used for computing data analysis metrics applied by the Sun Nuclear Data Extraction Tools.

## Contents

* [Full Width at Half Maximum](#full-width-at-half-maximum)
* [Flatness and Areal Symmetry](#flatness-and-areal-symmetry)
* [ArcCHECK Detector Interpolation](#arccheck-detector-interpolation)
* [Gamma Computation](#gamma-computation)

## Full Width at Half Maximum

When analyzing 1-D profiles, a common approach is the Full Width at Half Maximum (FWHM) definition of field width or field edge.  The `AnalyzeProfilerFields()` and `AnalyzeACFields()` compute FWHM in the following manner.  First, the index `I` of the maximum value `C` along the profile Y-dimension is identified, as follows:

```matlab
[C, I] = max(y);
```

Next, the `find()` function is used to find the __highest__ lower index just below half the maximum value and the __lowest__ upper index just below half maximum.  These indices are referred to as `lI` and `uI`.  Checks are included to verify that these indices are valid.

```matlab
lI = find(y(1:I) < C/2, 1, 'last');
uI = find(y(I:end) < C/2, 1, 'first');
```

Finally, spline-based interpolation is applied to find the exact position of the lower and upper half maximum values along the X-dimension, designated here as `l` and `u`, respectively:

```matlab
l = interp1(y(lI-1:lI+2), x(lI-1:lI+2), C/2, 'spline');
u = interp1(y(I+uI-3:I+uI), x(I+uI-3:I+uI), C/2, 'spline');
```

## Flatness and Areal Symmetry

Flatness and symmetry statistics describe the 1-D profiles extracted along the primary axes of measured data.  Although many definitions of these values exist in the literature, `AnalyzeProfilerFields()` computes flatness and areal symmetry according to the Varian protocol.  In this formalism, flatness *F* is computed as follows, where *d<sub>max</sub>* and *d<sub>min</sub>* are the maximum and minimum values in the central 80% of the profile (defined by the FWHM): 

*F = (d<sub>max</sub> - d<sub>min</sub>) / (d<sub>max</sub> + d<sub>min</sub>)*

The areal symmetry *S* is computed as follows, where *A<sub>upper</sub>* and *A<sub>lower</sub>* are the integrated areas from the profile central axis to the 80% of the larger and smaller FWHM-defined field edges, respectively:

*S = (A<sub>upper</sub> - A<sub>lower</sub>) / (A<sub>upper</sub> + A<sub>lower</sub>) x 2*

The integrated areas *A<sub>upper</sub>* and *A<sub>lower</sub>* are computed by linearly interpolating the profile into 10,000 samples and summing them.  Both the central percentage (80%) of the profile and the interpolation factor (10,000) can be adjusted by editing the variables `t` and `a` in `AnalyzeProfilerFields`, respectively. 

## ArcCHECK Detector Interpolation

The Sun Nuclear ArcCHECK contains diodes positioned in a helical pattern around the cylindrical axis of the phantom.  In order for `AnalyzeACFields()` to compute profile statistics on data collected by this configuration, interpolation is required.  Because the diodes are not spaced uniformly along the radial and longitudinal axis, conventional gridded techniques cannot be implied.  

`AnalyzeACFields()` uses Delaunay triangulation via MATLAB's `scatteredInterpolant` class.  Delaunay triangulation is well suited to scattered data interpolation problems because it has favorable geometric properties that produce good results, namely the rejection of sliver-shaped triangles/tetrahedra in favor of more equilateral-shaped ones and the empty circumcircle property that implicitly defines a nearest-neighbor relation between the points.  

The `scatteredInterpolant` object is created by concatenating three copies of the detector `data` (offset in the `theta` axes by 360 degrees), as shown below.  Note that the bilinear method is chosen.

```matlab
scatter = scatteredInterpolant(double([theta-360, theta, theta+360]'), ...
        double([y, y, y]'), ...
        double([data', data', data']'), 'linear', 'linear');
```

Each identified field (or frame) is then interpolated from a scattered grid to a default grid by executing the interpolation across a full grid defined by `itheta` and `iY`, shown below.  The grid spacing is one degree by 1 mm, and can be modified by editing the `meshgrid` function call in `AnalyzeACFields()`.

```matlab
[itheta, iY] = meshgrid(0:359, -10:0.1:10);
frames = scatter(itheta, iY);
```

All extracted profiles are then computed using this resampled dataset.

## Gamma Computation

The Gamma analysis performed during `AnalyzeProfilerFields()` execution is based on the formalism presented by D. A. Low et. al., [A technique for the quantitative evaluation of dose distributions.](http://www.ncbi.nlm.nih.gov/pubmed/9608475), Med Phys. 1998 May; 25(5): 656-61.  In this formalism, the Gamma quality index *&gamma;* is defined as follows for each point along the measured profile *R<sub>m</sub>* given the reference profile *R<sub>c</sub>*:

*&gamma; = min{&Gamma;(R<sub>m</sub>,R<sub>c</sub>}&forall;{R<sub>c</sub>}*

where:

*&Gamma; = &radic; (r^2(R<sub>m</sub>,R<sub>c</sub>)/&Delta;d<sub>M</sub>^2 + &delta;^2(R<sub>m</sub>,R<sub>c</sub>)/&Delta;D<sub>M</sub>^2)*,

*r(R<sub>m</sub>,R<sub>c</sub>) = | R<sub>c</sub> - R<sub>m</sub> |*,

*&delta;(R<sub>m</sub>,R<sub>c</sub>) = Dc(R<sub>c</sub>) - D<sub>m</sub>(R<sub>m</sub>)*,

*D<sub>c</sub>(R<sub>c</sub>)* and *D<sub>m</sub>(R<sub>m</sub>)* represent the reference and measured signal at each *R<sub>c</sub>* and *R<sub>m</sub>*, respectively, and

*&Delta;d<sub>M</sub>* and *&Delta;D<sub>M</sub>* represent the absolute and Distance To Agreement Gamma criterion (by default 2%/1mm), respectively.  

The absolute criterion is typically given in percent and can refer to a percent of the maximum dose (commonly called the global method) or a percentage of the voxel *R<sub>m</sub>* being evaluated (commonly called the local method).  The application is capable of computing gamma using either approach, and can be set when calling `CalcGamma` by passing a boolean value of 1 (for local) or 0 (for global).  By default, the global method (0) is used.

The computation applied in this application is the 1D algorithm, in that the distance to agreement criterion is evaluated only along the dimension of the reference profile when determining *min{&Gamma;(R<sub>m</sub>,R<sub>c</sub>}&forall;{R<sub>c</sub>}*. To accomplish this, the reference profile is shifted relative to the measured profile using linear 1D GPU (when available) interpolation.  For each shift, *&Gamma;(R<sub>m</sub>,R<sub>c</sub>}* is computed, and the minimum value *&gamma;* is determined.  

To improve computation efficiency, the computation space *&forall;{R<sub>c</sub>}* is limited to twice the distance to agreement parameter.  Thus, the maximum "real" Gamma index returned by the application is 2.