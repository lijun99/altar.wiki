# AlTar2 Development Schedule

## Contents to be included in the initial release

-  The framework with CATMIP MCMC algorithm
    - CPU (available at master branch)
    - GPU with both single/double precision (available at cuda branch)

-  Inverse problems (models)
    - Mogi (available at master branch)
    - cdm (available at master branch)
    - linear/static  (available at master/cuda branches)
    - kinematic (requires cascading, available at cuda branch)
    - static/kinematic inversions with Cp (available at cuda branch)  
    -  ???

-  Prior distributions
    - Uniform (available for both CPU/GPU)
    - Gaussian (available for both CPU/GPU)
    - Truncated Gaussian (available for GPU)
    - Laplace and truncated Laplace (to be added)
    - Moment magnitude scale (for earthquake, available for GPU)
    - ???

-    Job deployment
    - single host, multiple threads, multiple gpus (tested)
    - multiple hosts with slurm scheduler (tested)
    - multiple hosts with pbs scheduler (need some work from pyre)
    - jupyter notebook (need some work for step-by-step execution) 
    - ???

-  Documentations and tutorials

    to be done

- ???

## Current status 

The current [master branch](https://github.com/AlTarFramework/altar)


