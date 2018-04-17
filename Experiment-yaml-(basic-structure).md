The experiment yaml describes the basic structure of the experiment to be run. Each experiment consists of three steps: the estimator, maplab console, and the evaluation scripts.

# Basic structure
```yaml
experiment_name: my_experiment

app_package_name: rovioli
app_executable: rovioli

sensors_file: calibration_euroc

parameter_files:
 - my_parameter_file.yaml

datasets:
  - name: MH_01_easy
  - name: MH_02_easy
  - name: MH_03_medium

localization_map: my_awesome_map

console_commands:
  - load --map_folder <OUTPUT_MAP_FOLDER> --map_key <OUTPUT_MAP_KEY>
  - rtl
  - lc --lc_use_random_pnp_seed=false
  - optvi --ba_num_iterations 10
  - csv_export_vertices_only --csv_export_path <JOB_DIR>/csv/optvi

evaluation_scripts:
  - name: my_evaluation_script.py
  - package: my_package
    name: my_evaluation_executable
```

## Explanation of the fields
### experiment_name
Describes the name of this experiment file.

### app_package_name, app_executable
Describes the program to run in the estimator step. The program to be run is defined to be the executable named `app_executable` from the package `app_package_name`. Note: the application needs to be installed inside `devel/lib` in the catkin workspace.

### sensors_file
Can be used to specify the path (folder or file) of the calibration file. This is optional, but it is currently mandatory to specify a valid path in this field.

**Note:** Later versions of evaluation_tools may change the behavior of this field.

Search paths for the file:
- `<name>` (inside current working directory)
- `<root_folder>/<name>`
- `<root_folder>/calibrations/<name>`
- `<root_folder>/../calibrations/<name>`

(`<root_folder>` is the folder of the experiment yaml.)

### parameter_files
List of one or more parameter files. The experiment will be run for each of the defined parameter files individually.

See [[Parameter file]]

Search paths for the file:
- `<name>` (inside current working directory)
- `<root_folder>/<name>`
- `<root_folder>/parameter_files/<name>`
- `<root_folder>/../parameter_files/<name>`

(`<root_folder>` is the folder of the experiment yaml.)

### datasets
Contains a list where the `name` tags define the dataset to be run. The entire evaluation (estimator, console, evaluation) will be run individually for each dataset.

See [[Datasets]] for more details on how the `name` tag works.

### console_commands
Defines a list of commands that will be run in the console after the estimator step.

Placeholders can be used in here, see [[Available placeholders]]

### evaluation_scripts
Defines a list of the evaluation scripts to be run. The `name` tag in each list entry defines the name of the script to be run. Optionally, a `package` tag can also be defined, in which case the executable named `name` will be searched in the folder for the given package inside `<catkin_ws>/devel/lib`.

Search paths for the script if no `package` field is defined:
- `<name>` (inside current working directory)
- `<root_folder>/<name>`
- `<root_folder>/evaluation/<name>`
- `<root_folder>/../evaluation/<name>`

(`<root_folder>` is the folder of the experiment yaml.)