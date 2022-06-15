To make easier reproducibility, you can write all the Clam options in
a `yaml` file and use the command:

    clam-yaml.py -y YCONFIG PROGRAM EXTRA
	
where `YCONFIG` is the Yaml file that contains all the options. See
directory
[yaml-configurations](https://github.com/seahorn/clam/tree/master/yaml-configurations) for
examples. The command `clam-yaml.py` simply calls `clam.py` with the
options written in the `YCONFIG` file.
