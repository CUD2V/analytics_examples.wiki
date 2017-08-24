# Miscellaneous Notes related to project

## Using Docker for PostgreSQL

If running this process in a Docker container on Windows 10/2016, make sure you choose to use Linux containers. Postgres isn’t available in a Windows container. Also, on Windows, Postgres and docker don’t play well together - you’ll have to setup a persistent volume https://forums.docker.com/t/trying-to-get-postgres-to-work-on-persistent-windows-mount-two-issues/12456/5?u=friism

Since a Volume is required, to store persistent on Windows, must do this:

* docker volume create --name ohdsi-postgresql -d local
* docker run -p 5432:5432 -it --volume ohdsi-postgresql:/var/lib/postgresql/data postgres:latest

But max size is defaulted to 60GB, so have to modify size of image by editing MobyLinux.ps1 - set mine to 300GB
docker system df -v

I used PostgreSQL in Docker on both Windows and macOS. I didn't have any issues with Docker on macOS.

## Export files from BigQuery to AVRO format for loading into different BigQuery project

```shell
bq extract --destination_format=AVRO synpuf_omop.attribute_definition gs://hdc-sandbox-sr/synpuf/synpuf_avro/attribute_definition.avro
bq extract --destination_format=AVRO synpuf_omop.care_site gs://hdc-sandbox-sr/synpuf/synpuf_avro/care_site.avro
bq extract --destination_format=AVRO synpuf_omop.cdm_source gs://hdc-sandbox-sr/synpuf/synpuf_avro/cdm_source.avro
bq extract --destination_format=AVRO synpuf_omop.cohort gs://hdc-sandbox-sr/synpuf/synpuf_avro/cohort.avro
bq extract --destination_format=AVRO synpuf_omop.cohort_attribute gs://hdc-sandbox-sr/synpuf/synpuf_avro/cohort_attribute.avro
bq extract --destination_format=AVRO synpuf_omop.cohort_definition gs://hdc-sandbox-sr/synpuf/synpuf_avro/cohort_definition.avro
bq extract --destination_format=AVRO synpuf_omop.concept gs://hdc-sandbox-sr/synpuf/synpuf_avro/concept.avro
bq extract --destination_format=AVRO synpuf_omop.concept_class gs://hdc-sandbox-sr/synpuf/synpuf_avro/concept_class.avro
bq extract --destination_format=AVRO synpuf_omop.concept_synonym gs://hdc-sandbox-sr/synpuf/synpuf_avro/concept_synonym.avro
bq extract --destination_format=AVRO synpuf_omop.condition_era gs://hdc-sandbox-sr/synpuf/synpuf_avro/condition_era.avro
bq extract --destination_format=AVRO synpuf_omop.death gs://hdc-sandbox-sr/synpuf/synpuf_avro/death.avro
bq extract --destination_format=AVRO synpuf_omop.device_exposure gs://hdc-sandbox-sr/synpuf/synpuf_avro/device_exposure.avro
bq extract --destination_format=AVRO synpuf_omop.domain gs://hdc-sandbox-sr/synpuf/synpuf_avro/domain.avro
bq extract --destination_format=AVRO synpuf_omop.dose_era gs://hdc-sandbox-sr/synpuf/synpuf_avro/dose_era.avro
bq extract --destination_format=AVRO synpuf_omop.drug_cost gs://hdc-sandbox-sr/synpuf/synpuf_avro/drug_cost.avro
bq extract --destination_format=AVRO synpuf_omop.drug_era gs://hdc-sandbox-sr/synpuf/synpuf_avro/drug_era.avro
bq extract --destination_format=AVRO synpuf_omop.drug_exposure gs://hdc-sandbox-sr/synpuf/synpuf_avro/drug_exposure.avro
bq extract --destination_format=AVRO synpuf_omop.drug_strength gs://hdc-sandbox-sr/synpuf/synpuf_avro/drug_strength.avro
bq extract --destination_format=AVRO synpuf_omop.fact_relationship gs://hdc-sandbox-sr/synpuf/synpuf_avro/fact_relationship.avro
bq extract --destination_format=AVRO synpuf_omop.location gs://hdc-sandbox-sr/synpuf/synpuf_avro/location.avro
bq extract --destination_format=AVRO synpuf_omop.measurement gs://hdc-sandbox-sr/synpuf/synpuf_avro/measurement.avro
bq extract --destination_format=AVRO synpuf_omop.note gs://hdc-sandbox-sr/synpuf/synpuf_avro/note.avro
bq extract --destination_format=AVRO synpuf_omop.observation gs://hdc-sandbox-sr/synpuf/synpuf_avro/observation.avro
bq extract --destination_format=AVRO synpuf_omop.observation_period gs://hdc-sandbox-sr/synpuf/synpuf_avro/observation_period.avro
bq extract --destination_format=AVRO synpuf_omop.payer_plan_period gs://hdc-sandbox-sr/synpuf/synpuf_avro/payer_plan_period.avro
bq extract --destination_format=AVRO synpuf_omop.person gs://hdc-sandbox-sr/synpuf/synpuf_avro/person.avro
bq extract --destination_format=AVRO synpuf_omop.procedure_occurrence gs://hdc-sandbox-sr/synpuf/synpuf_avro/procedure_occurrence.avro
bq extract --destination_format=AVRO synpuf_omop.provider gs://hdc-sandbox-sr/synpuf/synpuf_avro/provider.avro
bq extract --destination_format=AVRO synpuf_omop.relationship gs://hdc-sandbox-sr/synpuf/synpuf_avro/relationship.avro
bq extract --destination_format=AVRO synpuf_omop.source_to_concept_map gs://hdc-sandbox-sr/synpuf/synpuf_avro/source_to_concept_map.avro
bq extract --destination_format=AVRO synpuf_omop.specimen gs://hdc-sandbox-sr/synpuf/synpuf_avro/specimen.avro
bq extract --destination_format=AVRO synpuf_omop.visit_cost gs://hdc-sandbox-sr/synpuf/synpuf_avro/visit_cost.avro
bq extract --destination_format=AVRO synpuf_omop.visit_occurrence gs://hdc-sandbox-sr/synpuf/synpuf_avro/visit_occurrence.avro
bq extract --destination_format=AVRO synpuf_omop.vocabulary gs://hdc-sandbox-sr/synpuf/synpuf_avro/vocabulary.avro
```

These files are too large to export as one .avro file, so have to be separated out into subfiles.

```shell
bq extract --destination_format=AVRO synpuf_omop.concept_ancestor gs://hdc-sandbox-sr/synpuf/synpuf_avro/concept_ancestor_*.avro
bq extract --destination_format=AVRO synpuf_omop.concept_relationship gs://hdc-sandbox-sr/synpuf/synpuf_avro/concept_relationship_*.avro
bq extract --destination_format=AVRO synpuf_omop.condition_occurrence gs://hdc-sandbox-sr/synpuf/synpuf_avro/condition_occurrence_*.avro
bq extract --destination_format=AVRO synpuf_omop.procedure_cost gs://hdc-sandbox-sr/synpuf/synpuf_avro/procedure_cost_*.avro
```

## Import files from aforementioned export to AVRO

```shell
bq load --source_format=AVRO synpuf_omop.attribute_definition gs://sop_bucket/synpuf_avro/attribute_definition.avro
bq load --source_format=AVRO synpuf_omop.care_site gs://sop_bucket/synpuf_avro/care_site.avro
bq load --source_format=AVRO synpuf_omop.cdm_source gs://sop_bucket/synpuf_avro/cdm_source.avro
bq load --source_format=AVRO synpuf_omop.cohort gs://sop_bucket/synpuf_avro/cohort.avro
bq load --source_format=AVRO synpuf_omop.cohort_attribute gs://sop_bucket/synpuf_avro/cohort_attribute.avro
bq load --source_format=AVRO synpuf_omop.cohort_definition gs://sop_bucket/synpuf_avro/cohort_definition.avro
bq load --source_format=AVRO synpuf_omop.concept gs://sop_bucket/synpuf_avro/concept.avro
bq load --source_format=AVRO synpuf_omop.concept_class gs://sop_bucket/synpuf_avro/concept_class.avro
bq load --source_format=AVRO synpuf_omop.concept_synonym gs://sop_bucket/synpuf_avro/concept_synonym.avro
bq load --source_format=AVRO synpuf_omop.condition_era gs://sop_bucket/synpuf_avro/condition_era.avro
bq load --source_format=AVRO synpuf_omop.death gs://sop_bucket/synpuf_avro/death.avro
bq load --source_format=AVRO synpuf_omop.device_exposure gs://sop_bucket/synpuf_avro/device_exposure.avro
bq load --source_format=AVRO synpuf_omop.domain gs://sop_bucket/synpuf_avro/domain.avro
bq load --source_format=AVRO synpuf_omop.dose_era gs://sop_bucket/synpuf_avro/dose_era.avro
bq load --source_format=AVRO synpuf_omop.drug_cost gs://sop_bucket/synpuf_avro/drug_cost.avro
bq load --source_format=AVRO synpuf_omop.drug_era gs://sop_bucket/synpuf_avro/drug_era.avro
bq load --source_format=AVRO synpuf_omop.drug_exposure gs://sop_bucket/synpuf_avro/drug_exposure.avro
bq load --source_format=AVRO synpuf_omop.drug_strength gs://sop_bucket/synpuf_avro/drug_strength.avro
bq load --source_format=AVRO synpuf_omop.fact_relationship gs://sop_bucket/synpuf_avro/fact_relationship.avro
bq load --source_format=AVRO synpuf_omop.location gs://sop_bucket/synpuf_avro/location.avro
bq load --source_format=AVRO synpuf_omop.measurement gs://sop_bucket/synpuf_avro/measurement.avro
bq load --source_format=AVRO synpuf_omop.note gs://sop_bucket/synpuf_avro/note.avro
bq load --source_format=AVRO synpuf_omop.observation gs://sop_bucket/synpuf_avro/observation.avro
bq load --source_format=AVRO synpuf_omop.observation_period gs://sop_bucket/synpuf_avro/observation_period.avro
bq load --source_format=AVRO synpuf_omop.payer_plan_period gs://sop_bucket/synpuf_avro/payer_plan_period.avro
bq load --source_format=AVRO synpuf_omop.person gs://sop_bucket/synpuf_avro/person.avro
bq load --source_format=AVRO synpuf_omop.procedure_occurrence gs://sop_bucket/synpuf_avro/procedure_occurrence.avro
bq load --source_format=AVRO synpuf_omop.provider gs://sop_bucket/synpuf_avro/provider.avro
bq load --source_format=AVRO synpuf_omop.relationship gs://sop_bucket/synpuf_avro/relationship.avro
bq load --source_format=AVRO synpuf_omop.source_to_concept_map gs://sop_bucket/synpuf_avro/source_to_concept_map.avro
bq load --source_format=AVRO synpuf_omop.specimen gs://sop_bucket/synpuf_avro/specimen.avro
bq load --source_format=AVRO synpuf_omop.visit_cost gs://sop_bucket/synpuf_avro/visit_cost.avro
bq load --source_format=AVRO synpuf_omop.visit_occurrence gs://sop_bucket/synpuf_avro/visit_occurrence.avro
bq load --source_format=AVRO synpuf_omop.vocabulary gs://sop_bucket/synpuf_avro/vocabulary.avro

bq load --source_format=AVRO synpuf_omop.concept_ancestor gs://sop_bucket/synpuf_avro/concept_ancestor_*.avro
bq load --source_format=AVRO synpuf_omop.concept_relationship gs://sop_bucket/synpuf_avro/concept_relationship_*.avro
bq load --source_format=AVRO synpuf_omop.condition_occurrence gs://sop_bucket/synpuf_avro/condition_occurrence_*.avro
bq load --source_format=AVRO synpuf_omop.procedure_cost gs://sop_bucket/synpuf_avro/procedure_cost_*.avro
```

## Setting up a Ngix server on Docker on Windows

Windows 10 (and possibly other versions of Windows) by default have a service listening on port 80. To allow Nginx to bind to port 80, follow instructions at https://www.mikeplate.com/2011/11/06/stop-http-sys-from-listening-on-port-80-in-windows/ Mainly, just run this as an administrator:

```shell
 netsh http add iplisten ipaddress=::
```

Docker command to create new instance of Nginx

```shell
docker run --name nginx_server -d -v /c/Users/russeset/Documents/docker/nginx/log:/var/log/nginx -v /c/Users/russeset/Documents/docker/nginx/html:/usr/share/nginx/html:ro -v /c/Users/russeset/Documents/docker/nginx/conf:/etc/nginx:ro -p 8080:80 -i nginx
```

## Overview of sharing data in BigQuery

http://blog.sunshineonacloudy.net/2015/03/howtopubliclyshareagooglebigquerydataset.html
