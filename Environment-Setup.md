This example uses Python, downloaded from [https://www.continuum.io/downloads](https://www.continuum.io/downloads). The Anaconda distribution is a data science oriented collection of software and software development tools that runs on Windows, macOS, and Linux.

Only default packages are used, so no additional steps are required beyond the initial install.

Here are the high level Python packages used:

* pandas
* IPython
* psycopg2
* pandas.io.sql
* bokeh

The example code is provided as a Jupyter notebook. Some versions of Jupypter encounter a problem when trying to load too much data into memory. Here's how to resolve the issue:

### How to fix "IOPub data rate exceeded" error

#### If you get this error:

> The notebook server will temporarily stop sending output
> to the client in order to avoid crashing it.
> To change this limit, set the config variable
> `--NotebookApp.iopub_data_rate_limit`.

Default value is 1000000

#### Solution

To fix it, do the following from a command line window:


`jupyter notebook --generate-config`
`Writing default config to: /Users/seth/.jupyter/jupyter_notebook_config.py`

Add this line:

`c.NotebookApp.iopub_data_rate_limit = 10000000`