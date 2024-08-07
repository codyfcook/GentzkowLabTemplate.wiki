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
query = f'''
select
    
from {config['trip_reports_table']}
group by 1
order by 1 asc 

d = client.query(query).to_dataframe()
'''


