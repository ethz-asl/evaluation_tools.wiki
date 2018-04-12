On top of the [basic structure](Experiment-yaml-(basic-structure)), the following advanced feature can be used in the experiment yaml.

### Multi-map experiements
Top-level field `create_job_for_each_dataset`, defaults to true if not specified.

If set to false, the experiment will be treated as a multi-map experiment, i.e. only one console and evaluation script instance will be run for all datasets.

### Additional dataset parameters
The dataset field can be augmented in the following way:
```
datasets:
  - name: MH_01_easy
    additional_parameters:
      my_parameter_1: my_value
      my_parameter_2: my_other_value
  - name: MH_02_easy
    additional_parameters:
      my_parameter_1: another_value
      my_parameter_2: this_value_is_also_different
```
This will provide additional placeholders to be used.
In the example above, the following console command could be run:
```yaml
console_commands:
  - load --map_folder <OUTPUT_MAP_FOLDER> --map_key <OUTPUT_MAP_KEY>
  - csv_export_vertices_only --csv_export_path <my_parameter_1>
```

Furthermore, the entire struct inside `additional_parameters` will be given as a command line yaml flag into the evaluation script.

### Evaluation script arguments
For the evaluation script, additional arguments can be specified.
```yaml
evaluation_scripts:
  - name: my_evaluation.py
    arguments:
      my_argument: my_value
```
This will add the argument `--my_argument=my_value` when the evaluation script is run. An arbitrary number of arguments can be specified this way.