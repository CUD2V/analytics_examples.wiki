This example analytic application was built using the Centers for Medicare and Medicaid Services (CMS) Synthetic Public Use File (SynPUF) data.

### Brief Background on CMS SynPUF Data
The data is a 2008 - 2010 5% sample of medicare beneficiaries that has been altered to de-identify patients. Rare diagnoses, procedure codes were suppressed. “a synthetic claim set was created from at least three different donors“ dates as well as days between events were altered. 

https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/
#### Goals and purpose of SynPUF data
1. allow data entrepreneurs to develop and create software and applications that may eventually be applied to actual CMS claims data;
1. train researchers on the use and complexity of conducting analyses with CMS claims data prior to initiating the process to obtain access to actual CMS data; and,
1. support safe data mining innovations that may reveal unanticipated knowledge gains while preserving beneficiary privacy.

**Warning:** Although these files have very limited inferential research value to draw conclusions about Medicare beneficiaries due to the synthetic processes used to create the files, they increase access to realistic Medicare claims data files in a timely and less expensive manner to spur the innovation necessary to achieve the goals of better care for beneficiaries and improve the health of the population. Univariate statistics and regression coefficients produced with the DE-SynPUF will be biased

#### More information on synthetic file creation process:
* https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/Downloads/SynPUF_DUG.pdf
* https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/Downloads/SynPUF_FAQ.pdf

### Loading Data for local PostgreSQL database
Follow instructions here: https://github.com/OHDSI/ETL-CMS/blob/master/python_etl/README.md

Follow shortcut method - steps 0, 3, 7 then rest of steps

#### Issues to watch out for
Due to transition between OMOP versions, the DRUG_STRENGTH table is (as of July 2017) missing the BOX_SIZE column. See these issues:

* https://github.com/OHDSI/CommonDataModel/issues/48
* https://github.com/OHDSI/ETL-CMS/issues/42
* https://github.com/OHDSI/ETL-CMS/issues/32

As a work around, I manually added the BOX_SIZE column and everything seems to be working ok so far.

Due to the size of the dataset, if you want the full SynPUF, you’ll need ~400GB of free space on your disk to do this whole process (keeping everything along the way - perhaps 250GB if you do more piecewise), and several days of processing time.

Also, make sure to check md5s as these are large downloads that may take many hours.

If running this process in a Docker container on Windows 10/2016, make sure you choose to use linux containers. Postgres isn’t available in a Windows container. Also, on windows, Postgres and docker don’t play well together - you’ll have to setup a persistent volume https://forums.docker.com/t/trying-to-get-postgres-to-work-on-persistent-windows-mount-two-issues/12456/5?u=friism

Since a Volume is required, to store persistent on windows, must do this:

* docker volume create --name ohdsi-postgresql -d local
* docker run -p 5432:5432 -it --volume ohdsi-postgresql:/var/lib/postgresql/data postgres:latest

But max size is defaulted to 60GB, so have to modify size of image by editing MobyLinux.ps1 - set mine to 300GB
docker system df -v

Also recommend increasing max_wal_size (4GB) and shared_buffer (depends on RAM - 512MB - 8GB)