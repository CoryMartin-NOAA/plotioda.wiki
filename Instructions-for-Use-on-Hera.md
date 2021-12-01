## Note: For first time using Python plotting / Cartopy on Hera:
Run the following script:
`/scratch1/NCEPDEV/da/Cory.R.Martin/Python/ln_cartopy.sh`

## As of 12/1/2021
```
module use /scratch1/NCEPDEV/da/Cory.R.Martin/Modulefiles/python/
module load plotioda
```

Sample YAML file:
```
ioda file: /scratch1/NCEPDEV/da/Cory.R.Martin/ncdiag.gdas_f006_nofov_nonsst_noxl.ob.PT6H.amsua_metop-a.2020-12-14T21:00:00Z.nc4
plots:
- type: map_scatter
  domain: global
  variable: brightness_temperature
  group: ObsValue
  channel: 3
  stats: true
  outfile: ./test_global_amsua_metopa_ch3.png
  title: 'AMSUA MetOp-A Ch 3'
  cycle string: '2020121500'
  colorbar label: 'brightness temperature (K)'
```

Sample usage:

```
plotioda test.yaml
```

