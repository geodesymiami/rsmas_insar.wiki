If you have the full RSMAS setup, just run (without data download):

```
process_rsmas.py $SAMPLESDIR/unittestGalapagosSenDT128.template --startmakerun --submit --remove_project_dir
```
As long as you have a $SCRATCHDIR this should (1) run ISCE, (2) run pysar. If successful you will have a S1_* file in your unittestGalapagosSenDT128/PYSAR directory

With data download:

```
process_rsmas.py $SAMPLESDIR/GalapagosSenDT128.template --submit
```
