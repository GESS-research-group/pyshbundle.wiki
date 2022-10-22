## Codes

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
calculates the spherical harmonic coefficients for a gridded global field by: 
<ul>
	<li>least squares </li>
	<li>weighted least squares </li>
	<li>approximate quadrature </li>
	<li>first Neumann method </li>
	<li>second Neumann method </li>
	<li>block mean values</li>
</ul><br>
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