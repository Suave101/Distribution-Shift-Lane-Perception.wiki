# Quickstart Guide

### 1. Download Docker Image
```
apptainer pull shift-detector.sif oras://[docker.io/alexanderdoyle313/shift-detector:latest](http://docker.io/alexanderdoyle313/shift-detector:latest)
```

### 2. Download Dataset
```
#!/bin/bash
curl -L -o ./culane.zip\
  https://www.kaggle.com/api/v1/datasets/download/manideep1108/culane
```

### 3. Run Image
```
apptainer exec \
    --nv \
    --bind /home1/username:/home1/username\
    shift-detector.sif \
    /app/experiment.dist/shift_detector \
    --source_dir ./Curvelanes/train \
    --source_list_path ./Curvelanes/train/train.txt \
    --target_dir /home1/username/Datasets/Curvelanes/valid \
    --target_list_path ./Curvelanes/valid/valid.txt \
    --num_runs 2 \
    --sample_size 50 \
    --batch_size 50 \
    --permutation_test_iterations 0 \
    --file_location ./ \
    imagenet_weights
```