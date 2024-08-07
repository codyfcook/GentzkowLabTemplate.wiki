# Setup

GCP includes a suite of different tools, similar to Amazon Web Services (AWS). For my research, I commonly use three: 
* BigQuery: relational database that can be queried with SQL 
* Buckets: storage buckets for any type of file 
* Vertex/Compute Engine VMs: virtual machines for running code that can be scaled up/down easily depending on computational needs. Vertex is built around JupyterLab so has an easy to access interface, but you can also use generic virtual machines. 

To setup access in your local environment, or on some other non-Google server (e.g., Grace at Yale), do the following: 
1. Install the `gcloud` command line tool ([details](https://cloud.google.com/sdk/docs/install))
2. Run `gcloud auth login` from terminal, which will open a browser page. Log into whichever Google account was given permissions 
3. Run `gcloud config set project [project_name]` (usually `model-housing`) 

Permissions, billing, etc. are all set at the project level, so any work you do has to be with the project variable configured. I also use a `communal-data' project to store data (mostly in BigQuery) that is commonly used in many different projects, e.g., shapefiles for Census tracts. 

# Example usage

There are web UIs for [BigQuery](https://console.cloud.google.com/bigquery?project=model-housing) and [Buckets](https://console.cloud.google.com/storage/browser?project=model-housing). However, I primarily use GCP tools via Python. 

## BigQuery 

Initialize client as follows: 
```python
import polars as pl 
import pandas as pd 
from google.cloud import bigquery

client = bigquery.Client()
```

Pulling data from BigQuery table
```python
# BigQuery is extremely efficient at running spatial joins.
# Here is an example that finds the tract of each LIHTC developments using its coordinates
query = f'''
select
    p.hud_id,
    tr.trct
from communal-data.LIHTC.projects p
join communal-data.geos.trct tr
    on st_covers(tr.geom, st_geogpoint(p.longitude, p.latitude)
```
# Pull to pandas 
d = client.query(query).to_dataframe()

# Or pull to polars 
d = pl.from_arrow(client.query(query).result().to_arrow())
'''

Creating a new BigQuery table, without pulling the data locally: 
```python
# Run the same query, but save to a destination
destination_table = 'communal-data.tmp.LIHTC_w_trcts' 
job_config = bigquery.QueryJobConfig(write_disposition='WRITE_TRUNCATE', # Overwrite existing table (otherwise do WRITE_APPEND)
                                     destination=destination_table)
query_job = client.query(query, job_config=job_config) 
query_job.result() # Wait for result to finish. Can let it run asynchronously by just omitting this line
```
For large tables (>50gb), it's often best to specify a [partition](https://cloud.google.com/bigquery/docs/partitioned-tables) column in the job config. 

Creating a new BigQuery table from a pandas DataFrame
```python
d = pd.DataFrame([[1,2,3], [4,5,6]], columns=['a', 'b', 'c'])
job_config = bigquery.LoadJobConfig(write_disposition='WRITE_TRUNCATE')
job = client.load_table_from_dataframe(d, destination_table, job_config=job_config) 
job.result()
```
For polars DataFrames you can just add `d.to_pandas()` first, or see [here](https://docs.pola.rs/user-guide/io/bigquery/#write). 

Delete a table 
```python
client.delete_table(destination_table, not_found_ok=True)
```

## GCP buckets
