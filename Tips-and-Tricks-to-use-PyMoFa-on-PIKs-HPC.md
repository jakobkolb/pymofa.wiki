to submit an experiment using pymofa to the slurm batch system, use

```
srun --mpi=pmi2 <...>
```

to ensure proper distribution of tasks between nodes.
With pmi1, sometimes the size of the environment detected by mpi4py is 1, regardless of number of tasks and nodes assigned to the job.