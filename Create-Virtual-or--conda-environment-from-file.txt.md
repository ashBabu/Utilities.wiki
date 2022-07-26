### Virtual environment
* `sudo apt install virtualenv`
* `virtualenv venv` to create new virtual environment called 'venv' 
* `source venv/bin/activate`
* `pip install -r requirements.txt`

### Conda
* Detailed instructions available [here](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#building-identical-conda-environments)

The highlights are

* `conda list --explicit`
* `conda list --explicit > spec-file.txt`

To use the spec file to create an identical environment on the same machine or another machine:

* `conda create --name myenv --file spec-file.txt`

To use the spec file to install its listed packages into an existing environment:

* `conda install --name myenv --file spec-file.txt`

My conda environment is available [here](https://github.com/ashBabu/Utilities/blob/937723db7f1f1dd6c2e8e08947249f8de8a8e51c/spec-file.txt)
