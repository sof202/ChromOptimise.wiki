# Processing times for scripts in the pipeline
SLURM workload manager has the feature of introducing a maximum wall time into each script. The default maximum wall time is set in the `#SBATCH` section of each script and can be overridden when setting the `--time` option when using `sbatch`. If the time of execution for a script exceeds this maximum wall time, it will terminate early. This is useful as it helps with workload management on HPCs that a large number of users have access to, and also reduces the effects of non-halting programs. 
\
Using bash builtins and time utilities, we were able to create estimates on how long each script is expected to take depending on the inputs and complexity of information. 
\
\
Note that processing times are likely to vary across systems, the scripts were tested on a high performance cluster (HPC) that is split into several compute nodes. Each script was ran on a compute node which have the following properties:
- CPUs -> 16
- Sockets -> 2
- Cores per socket -> 8
- Threads per core -> 1
- CPU clock speed -> 2.601 GHz (max)
- CPU model -> Intel(R) Xeon(R) CPU E5-2640 v3 
- Cache
    - L1i (information) -> 32K
    - L1d (data) -> 32K
    - L2 -> 256K
    - L3 -> 20 MB

The following presents an overview of the tests conducted and any inferences on the scripts utilized or associated with the pipeline.