## Before Installing
It is ***highly recommended*** to use the package in a separate environment to minimize potential dependency conflicts. As such, an *environment.yml* file is available on the GitHub and contains all the necessary dependencies for *matworkforge*. To create a conda environment using the provided file, use command:   
```
conda env create --file environment.yml
```
Activate your environment, then you can continue with installing *matworkforge*.
## Standard Installation
Begin by downloading the wheel (.whl) file from the GitHub. In your activated conda environment, use `pip install` followed by the filename to install the package. 

*Optional:* Verify the install using `pip check`, which will ensure there are no dependency conflicts or missing packages. 

## Editable Installation
Alternatively, *matworkforge* can be installed as an editable package. To install the package this way, you will first need to install Poetry, which is used to build the package and manage dependencies. It can be installed using:
```
conda install poetry
```
Once Poetry is installed, you can then either clone the GitHub repository or download and unpack the tar file. Either way, once the files are downloaded, navigate to the directory holding the package and use command:
```
poetry install
```
If the above command returns an error, run command `poetry self update` before trying again.

The Poetry docs are linked here for reference: [Poetry Docs](https://python-poetry.org/docs/).