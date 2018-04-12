In several locations of the experiment configuration, placeholders can be used. The following list describes all supported placeholders. In some cases, an index can be provided (indicated by `#`). This index describes the estimator instance index in a multi-map experiment (see [[Multi-map experiments]])

### `<BAG_FILENAME>`
Path to the dataset bag file.

### `<BAG_FOLDER>`
Folder of the bag file.

### `<SENSORS_YAML>`
Path to the sensor calibration file as specified in experiment yaml.

### `<LOCALIZATION_MAP>`
Path to the localization map as specified in the experiment yaml.

### `<OUTPUT_MAP_FOLDER>`, `<OUTPUT_MAP_FOLDER_#>`
Suggested folder to save the map in if it's needed for the console execution or the evaluation scripts.

### `<DATASET_NAME>`, `<DATASET_NAME_#>`, `<OUTPUT_MAP_KEY>`, `<OUTPUT_MAP_KEY_#>`
Dataset name, i.e. the basename of the bag path without the '.bag' extension. This is the suggested map key to use when the map is loaded into the console.

### `<JOB_DIR>`
Path of the job.

See [[Running an experiment]]

### `<DATASET_LOG_DIR>`
Suggested output folder for dataset-specific data, i.e. primarily output data from the estimator. This will be equal to `<JOB_DIR>/estimator_output_<DATASET_NAME>`.