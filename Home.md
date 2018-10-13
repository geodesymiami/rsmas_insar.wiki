**Priority 1:**

- Fixing bugs with run_operations when they come up
  - Download (Josh)
  - ISCE: May go away with latest version of ISCE (Falk/Sara
- Migrate to latest version of ISCE (Falk)

**Priority 2:**
- Parallelization of Pysar (Josh?)
- Squeesar code for Sara (Lily)
- Establish Coding Standards (best practices, GitHub organization, code reviews, documentation,
  splitting of code into modules) (David)

**Priority 3:**
- Replace createBatch.pl by createBatch.py (supporting LSF, PBS and later SLURM))(Josh)
- conda install of PySAR (Lily)
- get code to run in Korea (PBS) and on Wrangler (SLURM) (Josh and Falk)
- proper documentation of run_operations.py (finalize logging and parsing of log files, processing times) (Josh)
- investigate/use wrangler for data products (GEOTIFFS/HDF5) (Kawan)
- Use components of process_sentinel.py to create process_rsmas.py structure (modularize scripts) (Sara)

**Priority 4:**
- add generate_template to process_sentinel
- Optional use of parallel queue on Pegasus plus (modify ceateBatch.py) to avoid sharing of node with others 
  (using general queue someone else’s to high memory usage my kill the program
- Make S1* files compatible with QGIS (Kawan?)
- Get code to work on AWS (who?)
- `conda install` of ISCE (maybe?)
- move run_operations to virtual machine
- proper emailing of results:  start with email_insarmaps_results) (use python mail module?) 

**Others:**
- move everything from SVN to GitHub 
- compile old code using Conda-installed libs
- dockerize everything
- Google-Earth time-series file from pysar.

Also See Yunjun's ideas at:
https://sites.google.com/site/rsmasgeodesywiki/people/joshua-zahner



# **Next version of process_rsmas.py**

**generate_rsmas_run_files.py**

run_1_download

ssara_rsmas.py $TEMPLATE/AgungSenDT32.template |& tee >! out_ssara.log
dem_rsmas.py $TEMPLATE/AgungSenDT32.template   | >!out_dem_rsmas.log

run_2_process

sentinelStack_rsmas.py $TEMPLATE/AgungSenDT32.template    (create_stack_sentinel_run_files)
   
        clean_for_process

        sentinelStack
   
        execute_run_files

run_3_pysar

pysarApp.py $TEMPLATE/AgungSenDT32.template

run_4_insarmaps

ingest_insarmap.py $TEMPLATE/AgungSenDT32.template


**# execute_rsmas_run_files.py**


for item in run_file_list:
            createBatch.pl  

**It should create one or more files similar to this:**

download_ssara_rsmas.py   $SAMPLELSDIR/GalapagosSenDT128.template

downlaod_asfserial_rsmas.py  $SAMPLELSDIR/GalapagosSenDT128.template

dem_rsmas.py  $SAMPLELSDIR/GalapagosSenDT128.template

stacksentinel_rsmas.py  $SAMPLELSDIR/GalapagosSenDT128.template

execute_run_files.py  $SAMPLELSDIR/GalapagosSenDT128.template

pysarApp.py  $SAMPLELSDIR/GalapagosSenDT128.template

ingest_insamaps.py  $SAMPLELSDIR/GalapagosSenDT128.templat

geodmod.py  $SAMPLELSDIR/GalapagosSenDT128.template

#### It has been accomplished with following options:         (Sara 10/10/2018)

  example:

  process_rsmas.py  DIR/TEMPLATEFILE [options] [--bsub]

  [--startmakerun]       # skips data downloading using SSARA

  [--startprocess]       # skips data downloading and making run files

  [--startpysar]         # skips InSAR processing (needs a 'merged' directory)

  [--startinsarmaps]     # skips pysar  processing (needs a PYSAR directory)

  [--startjobstats]      # skips insarmaps processing (summarizes job statistics)

  [--stopsara]           # stops after ssara

  [--stopmakerun]        # stops after making run files

  [--stopprocess]        # stops after process

  [--stoppysar]          # stops after time series analysis

  [--stopinsarmaps]      # stops after insarmaps upload

  [--startssara]         # [default]


  [--insarmaps]          # append after other options to upload to insarmaps.miami.edu

  [--bsub]               # submits job using bsub (and send email when done)

  [--nomail]             # suppress emailing imagefiles of results (default is emailing)

  [--restart]            # removes project directory before starting download

  You can separately run processing step and execute run files by:

    "execute_rsmas_run_files.py templatefile starting_run stopping_run"

    Example for running run 1 to 4:

    execute_rsmas_run_files.py $TE/template 1 4