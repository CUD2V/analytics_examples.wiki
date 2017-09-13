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

## Options for getting access to a copy of the SynPUF data

As an FYI, due to the size of the full SynPUF data set, the steps and data provided below are just 1/20th of the full dataset.

### Google BigQuery

#### Hosted version
The data for this sample project is already hosted on a Google BigQuery project that has been publicly shared. To access it, go to https://bigquery.cloud.google.com/dataset/synpuf-omop-project:synpuf_omop If you don't already have a Google account, you will be required to create one. It may also prompt you to create a project or other Google Cloud items, but that is not necessary.

#### Load your own BigQuery
AVRO files (data + metadata) are available to be loaded directly into BigQuery.

Currently files are available at http://10.57.102.123 (contact this repo's owner for access)

You can load avro files via the (BigQuery)[https://bigquery.cloud.google.com/] webUI, or via command line. Here's a few examples of how to load avro files via command line:

```
bq load --source_format=AVRO synpuf_omop.vocabulary gs://sop_bucket/synpuf_avro/vocabulary.avro

bq load --source_format=AVRO synpuf_omop.concept_ancestor gs://sop_bucket/synpuf_avro/concept_ancestor_*.avro
```

For full list and additional details, see [[Miscellaneous Notes|Miscellaneous-Notes]]

### Build your own PostgreSQL database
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

I recommend increasing max_wal_size (4GB) and shared_buffer (depends on RAM - 512MB - 8GB) to improve performance.

### Import files into other DB type
SynPUF data is available in JSON and CSV formats at http://10.57.102.123 (contact this repo's owner for access)
