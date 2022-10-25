## Codes


### GRACE_Data_Driven_Correction_Vishwakarma 
#### Description: <br>
the function uses data-driven approach published and explained in [Vishwakarma et al. 2017, AGU WRR paper. doi:10.1002/2017WR021150](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2017WR021150). <br>

#### Inputs<br>
`F` &ensp;&ensp;&ensp;&ensp;a cell matrix with one column containing SH coefficients <br>
`cf` &ensp;&ensp;&ensp;&ensp;the column in F that contains SH coefficients from GRACE <br>
`GaussianR` &ensp;radius of the Gaussian filter (recommened = 400)  <br>
`basins`   &ensp;mask functions of basin, a cell data format with one column and each entry is a 360 x 720 matrix with 1 inside the catchment and 0 outside <br>
#### Outputs<br>
every output has a size (number of months x basins) <br>
`RecoveredTWS` &ensp;&ensp;&ensp;corrected data-driven time-series (Least Squares fit method) <br>
`RecoveredTWS2` &ensp;&ensp;&ensp;corrected data-driven time-series (shift and amplify method) <br>
`FilteredTS` &ensp;&ensp;&ensp;gaussian filtered GRACE TWS time-series for all the basins. <br>
#### Modules used<br>
>gaussian, cs2sc, gshs, gsha, naninterp, Phase_calc 
<br>




### gshs   
#### Description: <br>
Global Spherical Harmonic Synthesis <br>
#### Inputs<br>
`field` &ensp;set of SH coefficients, either in SC-triangle or CS-square format <br>
`quant` &ensp;[‘none’, ‘water’] <br>
`grd`   &ensp;&ensp;&ensp;[‘pole’, ‘mesh’, ‘block’, ‘cell’] <br>
`n`     &ensp;&ensp;&ensp;&ensp;&ensp;grid size parameter n. (default: n = lmax, determined from field) <br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;longitude samples: 2*n <br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;latitude samples n ('blocks') or n+1. <br>
`h`     &ensp;&ensp;&ensp;&ensp;&ensp;(default: 0), height above Earth mean radius [m] <br>
`jflag` &ensp;(default: true), determines whether to subtract GRS80. <be>
#### Outputs<be>
`gshs` &ensp;&ensp;Global spheric harmonic synthesis<br>
#### Modules used<br>
>cs2sc, normalklm, plm, eigengrav, ispec
<br>



### gsha
#### Description: <br>
calculates the spherical harmonic coefficients for a gridded global field by: <br>
	&ensp;&ensp;&ensp;• least squares <br>
	&ensp;&ensp;&ensp;• weighted least squares <br>
	&ensp;&ensp;&ensp;• approximate quadrature <br>
	&ensp;&ensp;&ensp;• first Neumann method <br>
	&ensp;&ensp;&ensp;• second Neumann method <br>
	&ensp;&ensp;&ensp;• block mean values <br>

#### Inputs<br>
`f` &ensp;&ensp;&ensp;&ensp;set of SH coefficients, either in SC-triangle or CS-square format <br>
`quant` &ensp;global field of size (lmax+1)*2*lmax or lmax*2*lmax <br>
`method` &ensp;string argument, defining the analysis method: <br>
	&ensp;&ensp;&ensp;`ls` &ensp;least squares <br>
	&ensp;&ensp;&ensp;`wls` &ensp;weighted least squares <br>
	&ensp;&ensp;&ensp;`aq` &ensp;approximate quadrature <br>
	&ensp;&ensp;&ensp;`fnm` &ensp;first Neumann method <br>
	&ensp;&ensp;&ensp;`snm` &ensp;second Neumann method <br>
	&ensp;&ensp;&ensp;`mean` block mean values <br>
`grd`   &ensp;optional string argument, defining the grid: <br>
	&ensp;&ensp;&ensp;`pole`, `mesh` &ensp; (default if lmax+1), equi-angular (lmax+1)*2*lmax, including poles and Greenwich meridian.  <br>
	&ensp;&ensp;&ensp;`block`, `cell` &ensp;(default if lmax), equi-angular block midpoints lmax*2lmax <br>
	&ensp;&ensp;&ensp;`neumann`, `gauss` &ensp;Gauss-Neumann grid (lmax+1)*2*lmax; where lmax is the maximum degree of development<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;longitude samples: 2*n <br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;latitude samples n ('blocks') or n+1. <br>
`h`     &ensp;&ensp;&ensp;&ensp;&ensp;(default: 0), height above Earth mean radius [m] <br>
`jflag` &ensp;(default: true), determines whether to subtract GRS80. <br>
#### Outputs<br>
`cs` &ensp;&ensp;&ensp;Clm, Slm in |C\S| format <br>
#### Modules used<br>
>plm, iplm, neumann, sc2cs 
<br>



### neumann
#### Description: <br>
returns the weights and nodes for Neumann's numerical integration <br>
NB1 In 1st N-method, length(x) should not become too high, since a linear system of this size is solved. Eg: 500.<br>
NB2 No use is made of potential symmetries of nodes.<br><br>



#### Inputs<br>
`inn` &ensp;&ensp;&ensp;&ensp;input; can either be `n` -> number of weights and number of base points; or `x` ->  base points (nodes) in the interval [-1;1]<br>
If the input is `n`, we apply 1st Neumann method <br>
If the input is `x`, we apply 2nd Neumann method <br>

#### Outputs<br>
`w` &ensp;&ensp;&ensp;quadrature weights <br>
`x` &ensp;&ensp;&ensp;base points (nodes) in the interval [-1;1]<br>
#### Modules used<br>
>plm, grule
<br>





### normalklm
#### Description: <br>
NORMALKLM returns an ellipsoidal normal field consisting of normalized -Jn, n=0,2,4,6,8<br>
Reference: J2,J4 values for hydrostatic equilibrium ellipsoid from Lambeck (1988) "Geophysical Geodesy", p.18<br>

#### Inputs<br>
`lmax` &ensp;&ensp;&ensp;&ensp;maximum degree<br>
`typ` &ensp;&ensp;&ensp;&ensp;&ensp;(default: wgs84) either `wgs84` (equipotential ellipsoid), `grs80`,or `he` (hydrostatic equilibrium ellipsoid)<br>

#### Outputs<br>
`nklm` &ensp;&ensp;&ensp;normal field in CS-format (sparse)<br>






### sc2cs 
#### Description: <br>
The function converts the rectangular (L+1)x(2L+1) matrix field, containing spherical harmonics coefficients in /S|C\ storage format into a square (L+1)x(L+1) matrix in |C\S| format. (inverse of cs2sc)<br>

#### Inputs<br>
`field` &ensp;&ensp;&ensp;&ensp;the rectangular (L+1)x(2L+1) matrix FIELD, containing spherical harmonics coefficients in /S|C\ storage format <br>

#### Outputs<br>
`cs` &ensp;&ensp;&ensp;&ensp;square (L+1)x(L+1) matrix in |C\S| format <br>



### cs2sc 
#### Description: <br>
The function converts the storage format into a square (L+1)x(L+1) matrix in |C\S| format to rectangular (L+1)x(2L+1) matrix field, containing spherical harmonics coefficients in /S|C\ . (inverse of sc2cs)<br>

#### Inputs<br>
`field` &ensp;&ensp;&ensp;&ensp;the square (L+1)x(L+1) matrix FIELD , containing spherical harmonics coefficients in |C\S| storage format <br>

#### Outputs<br>
`cs` &ensp;&ensp;&ensp;&ensp;rectangular (L+1)x(2L+1) matrix in  /S|C\format <br>






### grule 
#### Description: <br>
The function computes Gauss base points and weight factors using the algorithm given by Davis and Rabinowitz in 'Methods of Numerical Integration', page 365, Academic Press, 1975.<br>

#### Inputs<br>
`n` &ensp;&ensp;&ensp;&ensp;number of base points required <br>

#### Outputs<br>
`bp` &ensp;&ensp;&ensp;&ensp;A numpy array containing cosines of the base points <br>
`wf` &ensp;&ensp;&ensp;&ensp;A numpy array containing weight factor for computing integrals, etc. <br>








### Phase_calc 
#### Description: <br>
Computes the phase difference between two timeseries based on the Hilbert transform method by [Philip et al. (2012) doi:10.1029/2012GL052495](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2012GL052495). The function is called by the Grace_Data_Driven_Correction function based on the paper [Vishwakarma et al. 2017, AGU WRR paper. doi:10.1002/2017WR021150](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2017WR021150). <br>

#### Inputs<br>
`fts` &ensp;&ensp;&ensp;&ensp;filtered monthly fields  <br>
`ffts` &ensp;&ensp;&ensp;twice-filtered monthly fields  <br>

#### Outputs<br>
`ps` &ensp;&ensp;&ensp;&ensp;phase difference between filtered monthly fields and twice-filtered monthly fields <br>







### ispec 
#### Description: <br>
`ispec(a,b)` returns the function `F` from the spectra `a` to `b` <br>

#### Inputs<br>
`a` &ensp;&ensp;&ensp;&ensp;cosine coefficients  <br>
`b` &ensp;&ensp;&ensp;&ensp;(default: b = -9999) sine coefficients  <br>
`a` and `b` are defined by: <br>
`f(t) = a_0 + SUM_(i=1)^n2 a_i*cos(iwt) + b_i*sin(iwt)`
with <br>`w = ground-frequency` and <br>`n2 = half the number of samples (+1)`. <br>Note that no factor 2 appears in front of the sum.

#### Outputs<br>
`F = ispec(a,b)` &ensp;&ensp;&ensp;considers A the cosine- and B the sine-spectrum. <br>
`F = ispec(s)` &ensp;&ensp;&ensp;&ensp;assumes s is a list of `[a,b]` <br>
If  A and B are matrices, Fourier operations are columnwise.<br>
 





### gaussian 
#### Description: <br>
Delivers the spherical harmonic coefficients of a gaussian smoothing filter. The coefficients are calculates according to Wahr et. al. (1998) equation (34) and Swenson and Wahr equation (34)<br>

#### Inputs<br>
`L` &ensp;&ensp;&ensp;&ensp;(integer) maximum degree<br>
`cap` &ensp;&ensp;&ensp;&ensp;(integer) half width of Gaussian smoothing function [km]<br>

#### Outputs<br>
`Wl` &ensp;&ensp;&ensp;&ensp;[L+1 x 1]  smoothing coefficients<br>




### naninterp 
#### Description: <br>
Interpolates NaNs in the input timeseries using scipy PchipInterpolator (cubic interpolation)<br>

#### Inputs<br>
`X` &ensp;&ensp;&ensp;&ensp;numpy timeseries with some NaN values <br>

#### Outputs<br>
`X` &ensp;&ensp;&ensp;&ensp;input numpy timeseries with NaN values filled using scipy PchipInterpolator (cubic interpolation)<br>







### GRACEconstants 
#### Description: <br>
A python file consisting of frequently used constants for GRACE signal processing.<br>

#### Constants<br>
`clight = 2.99792458e8` &ensp;&ensp;&ensp;speed of light <br>
`G      = 6.67259e-11` &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;gravitational constant [m^3 /(kg s^2)] <br>
`au     = 149.597870691e9 ` &ensp;&ensp;&ensp;astronomical unit [m] <br>

**GRS80 defining constants**<br>
`ae     = 6378137 ` &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;semi-major axis of ellipsoid [m] <br>
`GM     = 3.986005e14` &ensp;&ensp;&ensp;&ensp;&ensp;geocentric grav. constant [m^3 / s^2] <br>
`J2     = 1.08263e-3` &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;earth's dyn. form factor (= -C20 unnormalized) <br>
`Omega  = 7.292115e-5` &ensp;&ensp;&ensp;mean ang. velocity [rad/s] <br>


**GRS80 derived constants**<br>
`flat = 1/298.257222101` &ensp;&ensp;flattening<br>
`J4   = -0.237091222e-5` &ensp;&ensp;&ensp;-C40 unnormalized <br>
`J6   =  0.608347e-8 ` &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;-C60 unnormalized<br>
`J8   = -0.1427e-10  ` &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;-C80 unnormalized<br>

