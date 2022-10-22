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
`jflag` &ensp;(default: true), determines whether to subtract GRS80. <be>
#### Outputs<be>
`gshs` &ensp;&ensp;Global spheric harmonic synthesis<br>
#### Modules used<br>
>cs2sc, normalklm, plm, eigengrav, ispec
<br>