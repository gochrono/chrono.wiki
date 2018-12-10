Chrono uses [pre-commit](https://pre-commit.com/) for dealing with Git hooks.

## Installing pre-commit ##

First, make sure you have Python 3 installed as well as Pip.

We'll also need `pipenv` to setup a virtual enviroment:
``` bash
$ pip install --user pipenv
```

Next setup the virtual env and install the required packages:
``` bash
$ pipenv install
$ pipenv run pre-commit install
```