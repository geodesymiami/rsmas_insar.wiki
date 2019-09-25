# This page lists common problems that users accounted and how they were solved:

* ## DEM download problem
 
I met a problem:   
File "/home/xiechou/rsmas_insar/minsar/dem_rsmas.py", line 98, in main
    raise Exception('ERROR starting dem.py subprocess')   # FA 8/19: I don't think this happens, errors are is output
Exception: ERROR starting dem.py subprocess
 
**Solution:**
Was caused by bad Internet connections.  Solved by keeping a local copy of the DEM.

* ## h5py problem about rsmas_insar
 
Hi Falk:
 
 I met a problem about h5py with I run process_rsmas.py. I listed the error as following:
 
  File "/home/user/utility/anaconda3/lib/python3.7/site-packages/h5py/__init__.py", line 26, in <module>
    from . import _errors
ImportError: libhdf5.so.101: cannot open shared object file: No such file or directory
 
I  uninstalled h5py and reinstalled h5py using conda, but the error was still there. Could you please tell me how to fix the problem?
 
**Solution: **
Hi Chou,
I never saw this. You may have something else in your Conda environment which causes conflicts. I see that you are installing in an area different than suggested in our setup.
Falk 
