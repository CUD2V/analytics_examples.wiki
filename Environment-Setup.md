This example uses Python 3 (but from my testing actually works as is with Python 2), downloaded from [https://www.continuum.io/downloads](https://www.continuum.io/downloads). The Anaconda distribution is a data science oriented collection of software and software development tools that runs on Windows, macOS, and Linux.

Here are the high level Python packages used:

* Anaconda Default Packages:
  * pandas
  * IPython
  * psycopg2
  * pandas.io.sql
  * bokeh
* Additional packages installed via conda or pip
  * pandas-gbq


### Notes on installing required libraries

You can install pandas-gbq via conda forge or pip:

`conda install pandas-gbq -c conda-forge`

or

`pip install pandas-gbq`


### How to fix "IOPub data rate exceeded" error
The example code is provided as a Jupyter notebook. Some versions of Jupypter encounter a problem when trying to load too much data into memory. Here's how to resolve the issue:

#### If you get this error:

```
The notebook server will temporarily stop sending output
to the client in order to avoid crashing it.
To change this limit, set the config variable
`--NotebookApp.iopub_data_rate_limit`.
```

The default value for iopub_data_rate_limit (at least in the version of Jupyter I'm running) is 1000000.

#### Solution

```
jupyter notebook --generate-config
Writing default config to: /Users/seth/.jupyter/jupyter_notebook_config.py
```

Add this line to the generated configuration file (or the configuration file you already have):

```
c.NotebookApp.iopub_data_rate_limit = 10000000
```
