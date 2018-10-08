_**Priority 1:**_

_- Fixing bugs with run_operations when they come up_

	_- Download (Josh)_

	_- ISCE: May go away with latest version of ISCE (Falk/Sara)_

_- Migrate to latest version of ISCE (Falk)_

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

run_3_pysar

pysarApp.py $TEMPLATE/AgungSenDT32.template

run_4_insarmaps

ingest_insarmap.py $TEMPLATE/AgungSenDT32.template


**# execute_rsmas_run_files.py**


for item in run_file_list:
            createBatch.pl  
