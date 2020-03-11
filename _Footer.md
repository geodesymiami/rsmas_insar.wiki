download_data.py calls two scripts. download_ssara.py and download_asfserial.py . The first uses ssara_federated_query-cj.py and the second the ASF python download script. The scripts can be called individually:

`download_ssara.py $SAMPLESDIR/GalapagosSenDT128.template --delta_lat 0.1`

`download_asf.py $SAMPLESDIR/GalapagosSenDT128.template --delta_lat 0.1` 

download_asf.py can download in parallel with the option `ssaraopt.parallel`, which corresponds to the number of threads to run in parallel, in the template file. `ssaraopt.parallel = auto` will use os.cpu_count() to get the number of threads in your system. `ssaraopt.parallel` can also be set to any positive integer. However, setting this number greater than the total number of threads, i.e `os.cpu_count()`, has no positive effect. On the contrary, it might be detrimental.