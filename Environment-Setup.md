This example uses Python, downloaded from [https://www.continuum.io/downloads](https://www.continuum.io/downloads). The Anaconda distribution is a data science oriented collection of software and software development tools that runs on Windows, macOS, and Linux.

Only default packages are used, so no additional steps are required beyond the initial install.

Here are the high level Python packages used:

* pandas
* IPython
* psycopg2
* pandas.io.sql
* bokeh
* pandas-gbq
* google_auth_oauthlib
* google-auth-httplib2


### Notes on installing required libraries

You can install pandas-gbq via pip or conda:

`pip install pandas-gbq`

or

`conda install pandas-gbq -c conda-forge`

Some required dependencies for pandas-gbq are only available via pip:

```
pip install --upgrade google_auth_oauthlib
pip install --upgrade google-auth-httplib2
```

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
