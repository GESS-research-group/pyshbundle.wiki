## Codes


## GRACEpy
#### Description: <br>
This script contains multiple functions listed below with their descriptions: <br>

#### Modules used<br>
>GRACEconstants
<br>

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





### upwcon 

#### Description: <br>
This function returns the upward continuation terms, which are the field values at a height above the earth's radius. 
<br>

#### Inputs<br>
`degree` &ensp;the spherical harmonic degree in a scalar or vector format, integer <br>
`height` &ensp;the height above the mean Earth radius in [m] in a scalar or vector format <br>

#### Outputs<be>
`uc` &ensp;&ensp;the upward continuation terms<br>



### lovenr
#### Description: <br>
returns the interpolated Love numbers of the Earth up to degree 200. Love numbers are a representation of the rigidity of the Earth. 
<br>

#### Inputs<br>
`lmax` &ensp;&ensp;&ensp;&ensp;the maximum degree <br>

#### Outputs<br>
`kn` &ensp;&ensp;&ensp; the Love number k <br>


### lovenrPREM
#### Description: <br>
for a degree lmax, it computes the Love and Shida number (l) of the Earth for different reference frames (provided by Olivier Francis from the PREM Earth model for selected degrees)
<br>


#### Inputs<br>
`lmax` &ensp;&ensp;&ensp;&ensp;the maximum degree <br>
`frame` &ensp;&ensp;&ensp;a string referring to the frame of reference <br>

#### Outputs<br>
`kn` &ensp;&ensp;&ensp;the Love number k <br>
`hn` &ensp;&ensp;&ensp;the Love number h <br>
`ln` &ensp;&ensp;&ensp;the Love number l <br>

## eigengrav
#### Description: <br>
This script contains multiple functions listed below with their descriptions: <br>

### sc2cs 
#### Description: <br>
The function yields the eigenvalues (isotropic spectral transfer) for switching between the following gravity related quantities:
<br> • gravitational potential [m2/s 2 ]
<br> • geoid height [m]
<br> • gravity disturbances [mGal]
<br> • gravity anomaly [mGal]
<br> • 2nd radial derivative of the field [E]
<br> • slope [arcsec]
<br> • equivalent water thickness [m] 
<br> • surface mass density
<br> • coefficient dependent
<br>

#### Inputs<br>
`lmax` &ensp;&ensp;&ensp;&ensp;the maximum degree <br>
`fstr` &ensp;&ensp;&ensp;&ensp;string for the relevant gravity related quantity with the following parameters<br>
	&ensp;&ensp;&ensp;`none` &ensp; &ensp;&ensp;&ensp;&ensp;           least squares <br>
	&ensp;&ensp;&ensp;`geoid` &ensp;&ensp;&ensp;&ensp;           weighted least squares <br>
	&ensp;&ensp;&ensp;`dg` or `gravity` &ensp; gravity anomaly, potential <br>
	&ensp;&ensp;&ensp;`tr` &ensp;   &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;           gravity disturbance <br>
	&ensp;&ensp;&ensp;`trr` &ensp;  &ensp;&ensp;&ensp;&ensp;&ensp;&ensp;           (d^2/dr^2) <br>
	&ensp;&ensp;&ensp;`slope`  &ensp; &ensp;&ensp;&ensp;                block mean values <br>
        &ensp;&ensp;&ensp;`water`  &ensp;  &ensp;&ensp;&ensp;            equivalent water thickness <br>
        &ensp;&ensp;&ensp;`smd`    &ensp; &ensp;&ensp;&ensp;             surface mass density <br>
        &ensp;&ensp;&ensp;`height`   &ensp; &ensp;&ensp;&ensp;           vertical displacements<br>

#### Outputs<br>
`tf` &ensp;&ensp;&ensp;&ensp; the transfer function <br>

#### Modules used<br>
>GRACEconstants, GRACEpy
<br>
