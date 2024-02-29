The easiest way to install the code in this package is using pip. If you are using Python, the `pip` command should be available to you on the command line.

#### Interactive visualization

If you simply want to use the interactive visualizer or crop images, the simplest way to do that will be with the following command:

```
pip install git+http://github.com/lbl-cbg/lmcontrol.git@6177897da9a62843d24321a41ba4323769ef8c55
```

### Other uses

This repository follows PEP 517 style packaging, so there are many ways to install the software. 

#### Contributing

The command above shows you how to install straight from the Git repository without the additional step of downloading code. You may want to have a easily accessible copy of the code locally so you can modify code and maybe contribute back. Start by checking out the code with `git`, and then installing the code with `pip`.

```bash
git clone git@github.com:lbl-cbg/lmcontrol.git
cd lmcontrol
pip install -e .
```

The `-e` flag provided to `pip` installs the code code in _editable_ mode. Any changes you make to your local copy of the code will be reflected when you run that code. 