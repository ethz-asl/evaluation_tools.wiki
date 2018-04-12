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
  url: http://robotics.ethz.ch/~asl-datasets/maplab/evaluation_datasets/MH_02_easy.tar.gz
  file_name: MH_02_easy/MH_02_easy.bag
```

## Description
### name
Defines the name of the dataset. This is used from the experiments yaml to refer to this dataset.

### dir
Defines the location of the dataset bag on disk.

### url
Remote location of the file. Can be a bag file or a tar.gz file.

### file_name
Location of the bag file inside the tar.gz for the `url` option.