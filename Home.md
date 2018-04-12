The purpose of this repository is to provide a generic framework for evaluation.

- [[Experiment yaml (basic structure)]]
- [[Experiment yaml (advanced structure)]]
- [[Datasets]]
- [[Parameter file]]
- [[Available placeholders]]
- [[Running an experiment]]

# Building Blocks (outdated)

## Experiments
Experiments are the basic building blocks of the evaluation framework.
Each experiment is defined in a YAML file and stored in the experiments folder, see here: https://github.com/ethz-asl/evaluation_tools/blob/master/experiments/sample_experiment.yaml

An experiment defines:
* the executable to be run,
* the dataset(s) to use,
* the calibration file(s),
* the runtime parameters,
* the (optional) pre-processing scripts to be run,
* the post-processing scripts to be run.

To run the experiments, use the [run_experiments.py script](https://github.com/ethz-asl/evaluation_tools/blob/master/python/run_experiment.py).

## Datasets
Experiments must specify which dataset or datasets will be used, by listing them
in the `datasets` tag of the `experiment.yaml` file. For now, only rosbags are supported.

The script will look for the rosbags in two places:
* First, it will try to find them inside your `evaluation_tools/datasets` folder.
* In case they are not there, it will look at the entries of the [datasets.yaml](https://github.com/ethz-asl/evaluation_tools/blob/master/datasets/datasets.yaml) file. If there is a match, it will try to
download the dataset into your local folder and use it from there. 

Datasets for evaluation are stored on the mapbox for now, under /mapbox-public/Datasets.

Whenever you want to use a dataset that is not listed in the [datasets.yaml](https://github.com/ethz-asl/evaluation_tools/blob/master/datasets/datasets.yaml) file but is online, please expand the list with the name and path of the dataset inside the NAS. This way, other machines will be able to run your experiments.

## Calibration
Calibration files should be checked in here in the calibration folder, and structured by robot/sensor-name, see here: https://github.com/ethz-asl/evaluation_tools/blob/master/calibrations/VI-Sensor/23011/ncamera_MVI1_0416.yaml

## Parameters
The parameter_files folder contains parameters in the form of YAML files. Example: [swe_test_parameters.yaml](https://github.com/ethz-asl/evaluation_tools/blob/master/parameter_files/swe_test_parameters.yaml)

There are four strings that act as placeholders for information that, in spite of being runtime parameters, should not be defined in these parameter files:
* LOG_DIR. This is the path to the folder where the results are stored, and can be specified via command-line,
* NCAM_CALIB_FILENAME. This is the path to the camera calibration file, and is specified in the experiment yaml file,
* ODOM_CALIB_FILENAME. Same as above, but for the odometry calibration file,
* BAG_FILENAME. This is also specified in the experiment yaml file.

## run_experiments.py
https://github.com/ethz-asl/evaluation_tools/blob/master/python/run_experiment.py
This is the hook to get started. 

# How it works (outdated)

In order to get an intuition of how the `run_experiments.py` script works, please take a look at [this diagram](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=evaluation_tools.xml#R7V1rc9o4F%2F41zOx%2BgPGVy0dCk7bzpk1n05nd%2FcQIW4A2xuKVTUj2168kS2BZMldjXNpMm5BjWZdzeXR0dKS03NHi7SMBy%2FkXHMKo5VjhW8v90HIce2Bb9AejvAuKP%2BhllBlBoaBtCc%2FoXyiI4sXZCoUwUQqmGEcpWqrEAMcxDNKMJt4FhOC1WmyKI7XVJZhB5SVGeA5AJPvR8bf0P1GYzjN63%2Blu6Z8gms1F27bdHWRPJiB4mRG8ikWLMY5h9mQBZDWi0WQOQrzOkdz7ljsiGKfZp8XbCEaMs5Jn8r30XXa05d7N00VEf7HpR%2F74oeRl%2B5CX6cAIjBWGltXX62kVwpByUfyKSTrHMxyD6H5LveOMgawGS22dNkre%2F2L0jjdwJOFvTrAsTxK%2BQYIWMIVE1PAPTNN3oT9glWJK2jb8iPGydHCSHXhFAtF9R2gaIDMoSvWEvNnIcu8JjnyEmHaGvNMCBEYgRa9QqRwINZxtym35ST8IlprZKzrzCqKVqLRDXyGreAzflpwLdCRMRF2woKO8i1I%2BzC7%2FOaEfZnkCkoQlVcJxinOVdN4BlYKsRnmLNoiKNVFarvaCAlCNXrKPi7cZQ4bONMLrYA5I2qEiW6AYpJhK7m6KomiEI%2FaZvuVO%2BRelJynBLzD3xOJfmyfSEpl%2B0AZCRLv%2FARGKAAjHlB4z2bP6cZwqtdgD1xV0qZ%2FWPu0XMnyFJIVvO2UvnjoDYZ8C9dqeJwjrLYK4g35Gm%2BfQw7fO15e%2Bbt%2FVmKNvdQvm6NRijdL0FHMcXMscZW9y9kj7n0A%2BjuCFzSfOiPXsDQarFEwi9iQGCzqL0YbpZEBnQ5CCBKaMMCV4wRSFW17RhjRVz8ml3MCWBAcwoSO8W89RCp9pr1jBNS12ksVVYBCeWzAI1x1oBmHLWS1vEF2%2FAoNwa5qf6rGGgW4Nfedq1jDQrCHC%2BIW7WkRR9dtVbmegKjel1KjcOhx9fbqIvreZ%2F9VXZwC%2FpilAKrii9N61lN62dK3%2F%2B%2F75YtNuL890Jga7dzWu25Z1LbbL7uS4nptJUUy%2FRZgu3RjscF8Q0%2Frdh6qgJ4QBSrh72SDsKU6stqt7mkbs2RDPkkivNjtgas9d92ugj2dAH%2F9aZjC4NOJfnnf9q0GIp%2FGOq0%2FRX5F4IvElWxrfNpZ0%2FatiyUDHkiartV%2BHWotXv2HEQzxCUAOrIKhNtFTWkfVKvLYVwZAQ8J4rtmQFkh0NOSUNbUWaVbkV8GaUhzlSjneRycKmLpJdmCsct565wqAYtixYsWacK0%2BxCK9KmnLoun%2FG4ZUFwkXoMESvMnLIYFZEHONJsszFF5MliPPBSsboJcXNKYJhLgaZL5Yj55owtGpqgwN%2BFoixKABDDvdHNXO7c0O%2Fe10%2Fs69p1j0hbMKuhuVKTPoQpvcDGAQmpk%2F6vudXNSEXme6YomaWKbBQAc9t51LbOr6KzTyuUI8jv2GWgs525eh8eCDB0hQ780MhCOZ5d7Sq6BmkHALpwegC7dCHPZOiD7o9F3QrWsV6qqLbtgFcLqbndvdSer7V6k3gpl%2BPnkuVVvXcuZqey%2F7k9Pyb2DQJcDxFs5bcG2H6yfnyM4WMHevA2bSKiLHt9KtU%2BIoVt3IdNbvCXl%2BVwCaQtmcJdcoiR44pp%2FwjAkHKtP8fPBHb7lT23McF%2FOV0DnkMgs4Giwyvfx5rcOu1Br%2B51nChdaNuDYWEBbfXKbC2QnNw9LkgxOs4wiDMezwWZZ4poH%2B7duB3%2B4oU%2FBqtwNWt4Gwd329GMA6HLEmPFggikCQoyIgPKDJuAPjKThjbgC%2F1p0rlceHNLLOBOYXYql0UWol97bfUfqGiDD%2FODv25fXM7Zf0qlre9iiOFnr5SqhK3D9DEaqHd7V3H0fEv6Oi4egifrFhUja07M7xFMXP1k4Cg5U%2BVFOIdGi%2BrBM29Sn0aJePJUxF4x4q2dpPyTAgvc3GusOj1dEdHCe5Q3786C2hmYMctAZ9aAjuevtn7Q08ZUpVV%2FXavp9%2F6ujaD%2B0oVu3nQXsi56dYL7YMLQbtvD4rRSr80Kl%2B%2F7rsm3a%2FchzpcDG6J7kNGEREbbdtx4%2Fdccv%2FwBzCZnuE8xAVNRndL799QZZsqzdw89OT2nWB5f2BiuXOhqVcudxs30%2BYAz7IOTycsFYiKR1cK1%2FWLa7qSIIC%2Bai9kEvWKwq8okajYjuzwof3yuxVHE3zddVHgOqe43f%2Bv2DHMO2p3aRtEaEY97CEtEcFpun1aTA1hB8yM1bAH7YQrKqvF9pZvei0JWCwjaDiaJ6eNrPqDk17OHo52jHBCdh8HvEKXtAOKB8vANsmA4rH8Z32fI55inh3hYhb%2BxiVEP%2BEpw0%2BKTZsnuTOZ%2BWwidsoXr6KQDSw7IROhF7hfpnvOXf7csgfL5VicuhuzM3bGDvEKkzUc09Kt3EHZbb6ZMf%2FsEvpkfQJMh%2FjWxoTpBKD%2FA5C%2B8OSzzfnBU3SiHmbnTzXuZXUNfTOp4sVau4hGjGjzE6KsGBoi%2BHNHt5NpeRaw7M6Eu6GE2cQcvELFSDbukiBu11hjdhkEffUh2HIx2cNGE82oR0fI4GrzcRxQ1CNgnBv%2FOJtuyqzzf2y5Qqt%2BEK8WXYsacCQMEesoiMY4zNy2w%2FuvYvVmMOs5hNvq6htTrfijZkSLPCnOriTjzYk50c1DiopQocgkAx93SrKEj01AgIuw%2FDvPOsIkhES6tlkikmAfu7mGpeZ16MdHkPJS8hF%2BhWRNEM9qgoBEKKsjhskuzmkEoxyawPCCLigw1Gb1Z2u2bf5iEYQO1rpLDEHr7gKTXZ2ti41H21694HpruFrmgX3KMHbNE3L5OjaEUxRzW35LCWipibkiV5eZPEEhlIEU7UITS4HdI1yqc7XkmvGRwmLSes11YLJzoJksmwIZzTRXJZVkLDdUtlZaL3tqM1ARgUrBTMah8DLzodlc%2FCz3lawIJSk7Hie9JsC%2FE27SEzjF%2FNdsTjcu5Q810GMWTNfnvlPC%2FdJJXFEyu7N8v%2F1ROrlR3qh0O53OjzyeWxFNbqGm43eTR9MEEAfTbNmlYzh1tmKUzE%2Fyt25Aq3YAXU7hbg7Lf2FaI4ayuYiqAUh2JXRj%2B2%2B%2FJb%2BrgSPBl4zOw3RkFXc4FkKWQZCP6sE3instcfOOIZq3veyL3a%2FJMmmPxrnyoo1Vt51iOXR%2FY7%2F4zHugF2Pt5vVUzHGLFZe90IHS3pQHELPdd3GZkzhLSStHRKimUCy15p1a9qDe%2FtSscGShPW1e2GDr6Zi2Z0M9m1sFjzoT5tQcxY1i9p1IsItxypLBTIl0uZQwLY0Rds05dWFvMKkqjbHtFE45tT1bP6TndQ2JjL5fRSajr2edXgmVjGlLZfbyK1vJdPeQ1n5DEpgEhHJ6ORheKZvpNBae7m5W29%2BLJJBkm3ZoscQkBbw6usBMNsvGDMVHrc3l44gw%2F2vIkQWz6XdTVK5G6cffKAzTH6uEr0OzY0sxXv9%2BGscMrKjF%2Ftub8ZcLT4%2FA75zZmrOL1zKmsqkMCBExjl3PpGBzD5Pnw3ey%2Bqv9PKcaEQqrZ6NWWJKM1XqbMVR%2BocZBY6X21GtbbpvdPtisQRA8YXZX5nPJdJebdajsnn5KwehP2YNKjinoNxZWi0SVpIGX79L%2Fcqx%2BEMeqlds%2FbzUjL%2FyXJ1UUqfCJlESHzPNJMykruf0z3JIB%2BopcoiMlxdKs0WI1JrsmPosfrz5VGVgTAVjsa8JhtwWd0wZMUrRgJ%2Bj2tnReO%2FFqMX6B71OS%2FTmecp7tbubwxo9xDKvVZ81MxFIht6GUzgnk%2BMNu1QWa6qdzwHogIrQgIhCEbO6eQLhNEGKwxeO1cj9KO%2F1SZdSsHha9bzg0Q698rOLe4YC3RlA8y%2FEHBGnmhlD2RdS7muMohKSzWZhNcRThdXbvieR4hHha5Ab5L8cjdC4mgmgN3pOWyLldEphkws0mKYmMXAU4OyIIeCCX%2F7HD0klP2SU5HR4V4yY4oUs1nul7%2FJrvbvhx%2FPD58f7r8Mt97s2zLpfej6zbnPeCrRQA6eto%2BGU8Gj5%2BvjN18oSmTSn4u7vw9OHpuC5UDpI3uNzxDDcdGpc7TjXLHf0g%2FLFY6hgXKt%2F%2BePr4x%2FALff7w%2BPTn6NPwj%2B%2BlAFYQG%2FP2VdFQiEH%2F8pSG7Oy1OFxMS%2Ft3Lf8DpbAD3lmX%2BAtirfCBLxTcOyYPRG1rKMgpO%2FzNTD6gIPydnwRve9UI1HXVG%2Fvavm9rAnVNF9xUcSu67evXoh8tz65Jns%2FDL98eqX1bo6evD58%2FMrlSm3%2F%2BKWTatoubPEah2tUIlf66%2FTO%2F%2FFnuLym79%2F8B), which includes a flowchart that explains how the script runs, as well as some sample configuration files (you can modify the diagram and copy parts of it if you click in the 'Open in New Window' button on the bottom).