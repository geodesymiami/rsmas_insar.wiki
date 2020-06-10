### Job scheduler and Queue
MinSAR runs on a variety of HPC platforms. Job scheduling is controlled by  `JOB_SCHEDULER` and `QUEUENAME`. 

Supported schedulers are SLURM, LSF, PBS. 

For each queue, job submission is controlled by  NUMBER_OF_CORES_PER_NODE, NUMBER_OF_THREADS_PER_CORE, MAX_MEMORY_PER_NODE, MAX_JOBS_PER_QUEUE .

### Job Submission Scheme
There are 2 different ways for job submission which is controlled by the environment variable JOB_SUBMISSION_SCHEME

> `singletask`           ---> submit each task of a batch file separately in a job (old way on pegasus)

> `multitask_singleNode` ---> distribute tasks of a batch file into jobs with one node (Stampede)

In addition, there are legacy submission schemes(multitask_multiNode, launcher_multitask_singleNode, launcher_multitask_multiNode)     

### Stampede2
On Stampede2 process_rsmas.py runs on the head node and submits the jobs using `sbatch`. You can logout from your shell using the `tmux` utility (`ctrl b d` to detach and `tmux a` or `tmux a -t 0` to re-attach), or use `at` to submit a job at a desired time  (default job submission scheme: `multitask_singleNode`).

```
process_rsmas.py $SAMPLESDIR/unittestGalapagosSenDT128.template --start dem
```
(without `--submit` option)

#### Share SCRATCHDIR
Set permissions to make SCRATCHDIR writable and WORK readable for group members:

```
chmod u=rwx,g=rwx,o=rwx -R $SCRATCHDIR
chmod u=rwx,g=rx,o=rx -R $STOCKYARD
```

Check your group using `groups` `G-820134 G-820609`. Add to your .bashrc  `umask 027`. For more information visit [this page](https://portal.tacc.utexas.edu/tutorials/sharing-project-files#displaypermissions) of Stampede User Guide. 

**Don't run on login node!!**  
If you do, your login will be disabled (you token will stop working). On the head node you need to run `smallbaseline_wrapper.py file.template --submit`. Else start an interactive node using the alias `idev or `idevdev` and then run `smallbaselineApp.py`.

### Pegasus
On pegasus we used to submit process_rsmas.py to a compute node (`--submit` submits using `bsub`). This occupies one job just for job submission. This is OK for shared single-core queues but not for systems without single-core queue such as Stampede2. Furthermore, many systems don't allow to submit jobs from a job. For now run:

```
process_rsmas.py $SAMPLESDIR/unittestGalapagosSenDT128.template --start dem --submit
```
(this uses `singletask` the plan is to eliminate  `--submit` as well.

### Future systems
High performance systems such as Frontera and Triton allow for only limited number of jobs.  On these systems we need to first start the job using e.g. 10 nodes, start process_rsmas.py and then submit jobs given the available cores but without calling the scheduler (`QUEUENAME=none` as on a Mac).  