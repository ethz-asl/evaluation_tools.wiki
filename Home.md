# Purpose

The purpose of this repository is to provide a generic framework for evaluation.

# Building Blocks

## Datasets
Datasets for evaluation are stored on the mapbox for now, under /mapbox-public/Datasets.
They should be registered on this list: https://github.com/ethz-asl/evaluation_tools/blob/master/datasets/datasets.yaml

## Calibration
Calibration files should be checked in here in the calibration folder, and structured by robot/sensor-name, see here: https://github.com/ethz-asl/evaluation_tools/blob/master/calibrations/VI-Sensor/23011/ncamera_MVI1_0416.yaml

## Experiments
Each experiment is defined in a YAML file and stored in the experiments folder, see here: https://github.com/ethz-asl/evaluation_tools/blob/master/experiments/vio_benchmark_euroc.yaml

An experiment defines:
### The executable to be run,
### the calibration file(s),
### the runtime parameters,
### the post-processing scripts to be run.

## run_experiments.py
https://github.com/ethz-asl/evaluation_tools/blob/master/python/run_experiment.py
This is the hook to get started. 

