# Nukita + Apptainer

## Hosting Solution

### Docker Hub
Here is the link to the docker repository with the CPU Based Image:
[hub.docker.com/repository/docker/alexanderdoyle313/shift-detector](https://hub.docker.com/repository/docker/alexanderdoyle313/shift-detector)

Prerequisites:
* Docker
* Apptainer

To install the container, run this command in the command prompt:
```
docker pull alexanderdoyle313/shift-detector
```

To run a sample run, you can run this command with your datasets:
```
apptainer exec \
    --nv \
    --bind /home1/username:/home1/username\
    shift-detector.sif \
    /app/experiment.dist/shift_detector \
    --source_dir /home1/username/Datasets/Curvelanes/train \
    --source_list_path /home1/username/Datasets/Curvelanes/train/train.txt \
    --target_dir /home1/username/Datasets/Curvelanes/valid \
    --target_list_path /home1/username/Datasets/Curvelanes/valid/valid.txt \
    --num_runs 2 \
    --sample_size 50 \
    --batch_size 50 \
    --permutation_test_iterations 0 \
    --file_location /home1/username/Distribution-Shift-Lane-Perception/experiment_output \
    imagenet_weights
```

### GitHub
* In Progress

## Build and Testing Logs

> Note: Run 1 is not the first run. It is the first recorded run. Also, Build 1 is not the first build.

### [Build_1](https://gist.github.com/Suave101/d56abcbd40e772191ade491433b0ab6c) - Succeeded in 65 min

#### [Run_1](https://gist.github.com/Suave101/424276368bb62fc7c5b2e0a2181e85ce) - Failed
* `TypeError` in JAX
* `IndexError` in NumPy
* Attempt fix by adding a `sitecustomize.py` file

#### [Run_2](https://gist.github.com/Suave101/42334e0b1b2a03353b50007b0041198f) - Failed
* Nuitka standalone binaries run in an isolated Python runtime and intentionally ignore host environment variables like `PYTHONPATH` and external `sitecustomize.py` files.
* We will patch to experiment.py to fix the errors found in `Run_1`

### [Build_2](https://gist.github.com/Suave101/df5f7c47f0f758e35f4c284e995c5a87) - Succeeded in 65 min

#### [Run_3](https://gist.github.com/Suave101/4fc78bfe4481757b748cfb4c9423675c) - Failed
* Increased sample size

#### [Run_4](https://gist.github.com/Suave101/645616275ded63dd5f3d71bff3e925c5) - Failed
* We must update `experiment.py`

### [Build_3](https://gist.github.com/Suave101/2dc0a5b3c22558c1a2626fb2bcfd2414) - Succeeded in 65 min

#### [Run_5](https://gist.github.com/Suave101/4aa64167e8ab05747a50ba7264e6f150) - Succeeded
* Succeeded using the following configuration:
```
apptainer exec \
    --nv \
    --bind /home1/username:/home1/username\
    shift-detector.sif \
    /app/experiment.dist/shift_detector \
    --source_dir /home1/username/Datasets/Datasets/Curvelanes/train \
    --source_list_path /home1/username/Datasets/Datasets/Curvelanes/train/train.txt \
    --target_dir /home1/username/Datasets/Datasets/Curvelanes/valid \
    --target_list_path /home1/username/Datasets/Datasets/Curvelanes/valid/valid.txt \
    --num_runs 2 \
    --sample_size 50 \
    --batch_size 50 \
    --permutation_test_iterations 0 \
    --file_location /home1/username/Distribution-Shift-Lane-Perception/experiment_output \
    imagenet_weights
```

#### [Run_6](https://gist.github.com/Suave101/926bc0e246c16a420ffafe80acf525e3) - Exceeded Runtime Allowance
* Large Scale Run
* Ran with 4 Hours of allotted time on Slurm Cluster
* Fix by running with an allotted time of 12 Hours

#### [Run_7](https://gist.github.com/Suave101/5b624be5ac9c2a165842126abfc6724d) - Succeeded