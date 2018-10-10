If you have the full RSMAS setup, just run

process_sentinel.py $SAMPLESDIR/GalapagosSenDT128.template --bsub

As long as you have a $SCRATCHDIR this should (1) download the data, (2) run ISCE, (3) run pysar.
If everything is successful you will have a S1_* file in the GalapagosSenDT128/PYSAR directory