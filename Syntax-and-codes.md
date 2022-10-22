## Codes

1. #`gshs`   
**Description:** Global Spherical Harmonic Synthesis <br>
**Inputs**<br>
`field` <t>set of SH coefficients, either in SC-triangle or CS-square format <br>
`quant` <t>[‘none’, ‘water’] <br>
`grd`   <t>[‘pole’, ‘mesh’, ‘block’, ‘cell’] <br>
`n`     <t>grid size parameter n. (default: n = lmax, determined from field) <br>
longitude samples: 2*n <br>
latitude samples n ('blocks') or n+1. <br>
`h`     <t>(default: 0), height above Earth mean radius [m] <br>
`jflag` <t>(default: true), determines whether to subtract GRS80. <br>
2. `gshs`