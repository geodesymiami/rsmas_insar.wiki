We are trying to use the following parameters for consistency of the processing results. The Intermediate resolution parameters are similar to the ARIA Standard Products. (Low res and very low res need to be finalized)
* High resolution

TBD

* **Intermediate resolution**
```
topsStack.azimuthLooks              = 7                                                 # comment                                         
topsStack.rangeLooks                = 19                                                # comment                                         
mintpy.geocode.latStep              = 0.0008                                            #[0.0-90.0 / None], auto for None, output resolution in degree
mintpy.geocode.lonStep              = 0.0008                                            #[0.0-180.0 / None], auto for None - calculate from lookup file
```
* **Low resolution**
```
topsStack.azimuthLooks              = 14                          # comment                                         
topsStack.rangeLooks                = 38                         # comment 
mintpy.geocode.latStep              = 0.002                      # [0.0-90.0 / None], auto for None, output resolution in degree
mintpy.geocode.lonStep              = 0.002                      # [0.0-180.0 / None], auto for None - calculate from lookup file
```                                        
* **Very low resolution**
```
topsStack.azimuthLooks              = 21                          # comment                                         
topsStack.rangeLooks                = 54                         # comment 
mintpy.geocode.latStep              = 0.0025                      # [0.0-90.0 / None], auto for None, output resolution in degree
mintpy.geocode.lonStep              = 0.0025                      # [0.0-180.0 / None], auto for None - calculate from lookup file
```