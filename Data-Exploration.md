# Data Exploration

## First step is to get an idea of how much data we're looking at. Used some SQL and a python program called csvkit.

```sql
SELECT 'select count(1) ' || table_name || '_count FROM ' || table_schema || '.' || table_name || ';'
	FROM information_schema.tables
    WHERE table_schema = 'synpuf5'
    ORDER BY table_name;
```

Saved output to csv file. csvkit is an excellent toolkit for dealing with csv files - has some advanced capabilities including grep, format conversion, summary statistics.

* Official Documentation: https://csvkit.readthedocs.io/
* Brief Overview: https://source.opennews.org/articles/eleven-awesome-things-you-can-do-csvkit/
* Brief Overview: https://miguelpaz.github.io/csvkit-tutorial.html

csvlook table_row_count.csv

```
|------------------------------+-------------|
|  omop synpuf table name      |  row count  |
|------------------------------+-------------|
|  attribute_definition_count  | 0           |
|  care_site_count             | 239,158     |
|  cdm_source_count            | 0           |
|  cohort_count                | 0           |
|  cohort_attribute_count      | 0           |
|  cohort_definition_count     | 0           |
|  concept_count               | 3,741,872   |
|  concept_ancestor_count      | 110,168,816 |
|  concept_class_count         | 296         |
|  concept_relationship_count  | 25,291,322  |
|  concept_synonym_count       | 5,111,432   |
|  condition_era_count         | 11,168,043  |
|  condition_occurrence_count  | 14,455,993  |
|  death_count                 | 5461        |
|  device_cost_count           | 0           |
|  device_exposure_count       | 224,505     |
|  domain_count                | 39          |
|  dose_era_count              | 0           |
|  drug_cost_count             | 5,552,421   |
|  drug_era_count              | 5,810,592   |
|  drug_exposure_count         | 6,303,388   |
|  drug_strength_count         | 2,320,529   |
|  fact_relationship_count     | 0           |
|  location_count              | 3088        |
|  measurement_count           | 3,704,839   |
|  note_count                  | 0           |
|  observation_count           | 1,876,834   |
|  observation_period_count    | 104,891     |
|  payer_plan_period_count     | 389,231     |
|  person_count                | 116,352     |
|  procedure_cost_count        | 31,821,927  |
|  procedure_occurrence_count  | 13,926,771  |
|  provider_count              | 635,456     |
|  relationship_count          | 404         |
|  source_to_concept_map_count | 0           |
|  specimen_count              | 0           |
|  visit_cost_count            | 0           |
|  visit_occurrence_count      | 5,579,542   |
|  vocabulary_count            | 42          |
|------------------------------+-------------|
```

Example of csvstat on provider
```
csvstat ./provider.csv
  1. provider_id
	<class 'int'>
	Nulls: False
	Min: 1
	Max: 635456
	Sum: 201902481696
	Mean: 317728.5
	Median: 317728.5
	Standard Deviation: 183440.34632836023
	Unique values: 635456
  2. provider_name
	<class 'NoneType'>
	Nulls: True
	Values:
  3. npi
	<class 'str'>
	Nulls: False
	Unique values: 635456
	Max length: 10
  4. dea
	<class 'NoneType'>
	Nulls: True
	Values:
```

## Look at observations

### General information on observations
```sql
select
	person_id,
    observation_date,
    observation_concept_id,
    c1.concept_name as observation_concept_name,
    -- type is always chief complaint
    -- observation_type_concept_id,
    observation_source_concept_id,
    c2.concept_name as observation_source_concept_name
from synpuf5.observation o
left join synpuf5.concept c1 on o.observation_concept_id = c1.concept_id
left join synpuf5.concept c2 on o.observation_source_concept_id = c2.concept_id
limit 100;
```

Most common observations

```sql
select observation_concept_id, c.concept_name, count(1) observation_count
from synpuf5.observation o
left join synpuf5.concept c on o.observation_concept_id = c.concept_id
group by observation_concept_id, c.concept_name
order by observation_count desc;
```

### Observations by Provider
```sql
-- observations by provider
-- some have several thousand observations
select provider_id, count(provider_id) cp
from synpuf5.observation
group by provider_id
order by cp desc;
```

## Providers
```sql
-- most fields null - really just have care_site_id
select * from synpuf5.provider
limit 100;
```

## Measurements, Procedures

```sql
select min(measurement_date), max(measurement_date) from synpuf5.measurement
limit 100;

select * from synpuf5.measurement
limit 100;

select * from synpuf5.procedure_cost
limit 100;
select * from synpuf5.procedure_occurrence
limit 100;

select * from synpuf5.concept
limit 100;
```

## Persons (Patients)

```sql
select min(year_of_birth), max(year_of_birth) from synpuf5.person;

select year_of_birth, count(year_of_birth)
from synpuf5.person
group by year_of_birth
order by year_of_birth;

select
	person_id,
	condition_concept_id,
    c1.concept_name condition_name,
    condition_start_date,
	condition_end_date,
    condition_type_concept_id,
    c2.concept_name type_name,
    -- stop_reason, -- this coulmn is always null
    provider_id,
    visit_occurrence_id
from synpuf5.condition_occurrence co
--tablesample BERNOULLI (1)
left join synpuf5.concept c1 on co.condition_concept_id = c1.concept_id
left join synpuf5.concept c2 on co.condition_type_concept_id = c2.concept_id
where
condition_concept_id != 0
--AND c1.concept_name = 'Asthma'
AND person_id = '1908'
ORDER BY condition_start_date
limit 100;
-- 'Degeneration of cervical intervertebral disc'
-- 'Intrinsic asthma without status asthmaticus'
```

## Conditions

```sql
— most common conditions
select
	count(1) frequency,
    condition_concept_id,
    c1.concept_name condition_name
from synpuf5.condition_occurrence co
left join synpuf5.concept c1 on co.condition_concept_id = c1.concept_id
where
condition_concept_id != 0
group by condition_concept_id, c1.concept_name
order by frequency desc
limit 100;
```

## Devices

Information on devices used in visits (appears to be mostly needles)

```sql
select
	person_id,
    provider_id,
    visit_occurrence_id,
    device_concept_id,
    c1.concept_name,
    device_exposure_start_date,
    device_exposure_end_date,
    device_type_concept_id,
    c2.concept_name
from synpuf5.device_exposure
tablesample BERNOULLI (1)
left join synpuf5.concept c1 on device_concept_id = c1.concept_id
left join synpuf5.concept c2 on device_type_concept_id = c2.concept_id
where device_concept_id != 0
limit 100;
```

## Deaths

It appears that the only thing we really know is when someone dies.

```sql
select
	person_id,
    death_date
    -- death_type_concept_id, -- this is always 38003565
    -- concept_name           -- this is always 'Payer enrollment status "Deceased"'
    --cause_concept_id,       -- this column always null
    --cause_source_value,     -- this column always null
    --cause_source_concept_id -- this column is always 0 - unknown concept
from synpuf5.death
--left join synpuf5.concept on death_type_concept_id = concept_id;
```
