## Codes

### gshs   
#### Description: 
>Global Spherical Harmonic Synthesis <br>
#### Inputs<br>
`field` &ensp;set of SH coefficients, either in SC-triangle or CS-square format <br>
`quant` [‘none’, ‘water’] <br>
`grd`   [‘pole’, ‘mesh’, ‘block’, ‘cell’] <br>
`n`     grid size parameter n. (default: n = lmax, determined from field) <br>
longitude samples: 2*n <br>
latitude samples n ('blocks') or n+1. <br>
`h`     (default: 0), height above Earth mean radius [m] <br>
`jflag` (default: true), determines whether to subtract GRS80. <be>
#### Outputs<be>
`gshs` Global spheric harmonic synthesis<br>
#### Modules used<br>
>cs2sc, normalklm, plm, eigengrav, ispec
2. `gshs`