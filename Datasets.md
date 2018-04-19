Dataset in the experiment yaml can be defined in two ways.

# Direct path
The `name` tag of the datasets list can refer to a path on the local file system from which the dataset will be used.

# Datasets yaml file
A `datasets.yaml` can be provided in one of the following locations:
- `datasets.yaml` (inside current working directory)
- `<root_folder>/datasets.yaml`
- `<root_folder>/datasets/datasets.yaml`
- `<root_folder>/../datasets/datasets.yaml`

(`<root_folder>` is the folder of the experiment yaml.)

## Example
```yaml
- name: MH_01_easy
  url: http://robotics.ethz.ch/~asl-datasets/maplab/evaluation_datasets/MH_01_easy.tar.gz
  file_name: MH_01_easy/MH_01_easy.bag
- name: MH_02_easy
  file_name: MH_02_easy.bag
  dir: /data/asl-datasets/maplab/evaluation_datasets/
  copy_file: false
- name: MH_03_medium
  file_name: MH_03_medium.bag
  dir: /data/asl-datasets/maplab/evaluation_datasets/
  copy_file: true
```
## Description
The `name` tag defines its name. This is used from the experiments yaml to refer to this dataset.

The usage of the other tags depends on the type. One of `dir` or `url` needs to be defined to specify the type.

### dir type
A dir type dataset entry will obtain the dataset from the local file system.

In the standard case, the dataset bag is taken from `<dir>/<name>`. If `file_name` is specified, then the bag file path is given by `<dir>/<name>/<file_name>`.

By default, the dataset is copied to the local datasets folder (where the `dataset.yaml` is located in). This only works if the path `<dir>/<name>` is a file and not a folder. By setting `copy_file` to false, only a symlink to `<dir>/<name>` is created within the local datasets folder.

### url type
A url type dataset entry will obtain the dataset from a remote server.

The name in `url` refers to the link of a `.tar.gz` file. This will be downloaded an extracted in the local datasets folder (the folder with the `datasets.yaml`). The `file_name` tag indicates the relative location of the bag file within the archive.