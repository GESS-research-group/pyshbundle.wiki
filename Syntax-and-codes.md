## Codes

1. #`gshs`   
**Description:** Global Spherical Harmonic Synthesis
**Inputs**
`field` <t>set of SH coefficients, either in SC-triangle or CS-square format 
`quant` <t>[‘none’, ‘water’] 
`grd`   <t>[‘pole’, ‘mesh’, ‘block’, ‘cell’] 
`n`     <t>grid size parameter n. (default: n = lmax, determined from field) <br>
longitude samples: 2*n <br>
latitude samples n ('blocks') or n+1. <br>
`h`     <t>(default: 0), height above Earth mean radius [m] 
`jflag` <t>(default: true), determines whether to subtract GRS80. 
2. `gshs`