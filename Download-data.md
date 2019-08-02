This step is using `download_rsmas.py` script:

It will download data based on the options given in template as `ssaraopt`:

```################################# ssara option Parameters #################################
ssaraopt.platform                     = None         # platform name [SENTINEL-1A, ...]
ssaraopt.relativeOrbit                = None         # relative orbit number
ssaraopt.frame                        = None         # frame number
ssaraopt.startDate                    = None         # starting acquisition date [YYYYMMDD]
ssaraopt.endDate                      = None         # ending acquisition date [YYYYMMDD]
```

sometimes it cannot find the proper dataset based on frame number, then it will find based on bounding box of the desired area of processing, given as the option `topsStack.boundingBox` in template:
```
topsStack.boundingBox      = None   # [ '-1 0.15 -91.7 -90.9'] lat_south lat_north lon_west lon_east
```

Example:
```
download_rsmas.py $SAMPLESDIR/unittestGalapagosSenDT128.template
# submit as a job:
download_rsmas.py $SAMPLESDIR/unittestGalapagosSenDT128.template --submit
# value to add to latitude from boundingBox field, default is 0.0 :       
download_rsmas.py $SAMPLESDIR/unittestGalapagosSenDT128.template --delta_lat 0.1  
 
```


