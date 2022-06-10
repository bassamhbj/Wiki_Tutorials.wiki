# Pipeline: Azure Blob storage to Snowflake
Create a pipeline in Azure Data Factory that copy JSON data from Azure Blob storage to Snowflake SQL table.

This is a simple pipeline with only a few steps:
1. Connect to Blob Storage
2. Load JSON file from Blob Storage
3. Transform JSON (semi-structured) data to structured data
4. Connect to Snowflake
5. Insert data into Snowflake table

## What you need
* Azure Account (free or paid account)  
Resources:
  * Azure Storage Account
  * Azure Data Factory
* Snowflake account (free or paid account)

## Setup Snowflake environment
Here we will create a Data Warehouse (for query processing) and a Database.
1. Create a new Worksheet and type and run the following query for create a Data Warehouse.
```
create or replace warehouse <dw-name> with
  warehouse_size = 'X-SMALL'  -- the smallest size for keep low cost
  auto_suspend = 180          -- auto shootdown the data warehouse after 3 minutes of inactivity
  auto_resume = true          -- the data warehouse will start automatically when a query is submitted
  initially_suspended = true; -- create a data warehouse without starting if for save cost
```
2. In the same worksheet, type and run the following query for create a Database.  
```
create or replace database <database_name>;
```

3. Create a table for save the data that will be imported from Azure Blob Storage.
   For this tutorial, we will create two columns: name and age.
```
use schema <database_name>.public;

create or replace table <table_name> (
  name string, -- <column_name> type
  age int      -- <column_name> type
);
```

## Prepare sample Json data
For this tutorial we will import a list of users that will contain the name and age of each user.
1. Create a json file and save it.
```
{
    "users": [
        { 
            "name": "test_user_1",
            "age": 10 
        },
        { 
            "name": "test_user_2",
            "age": 20 
        },
        { 
            "name": "test_user_3",
            "age": 30 
        },
        { 
            "name": "test_user_4",
            "age": 40 
        },
        { 
            "name": "test_user_5",
            "age": 50 
        },
        { 
            "name": "test_user_6",
            "age": 60
        }
    ]
}
```
2. Upload the json file to blob storage. 

## Azure Data Factory basic knowledge
First, lets define a few basic concepts about Azure Data Factory.
### What is Azure Data Factory
Azure Data Factory (ADF) is a cloud-based data integration service, that orchestrate data between data sources and cloud compute resources.
ADF collects data from a diverse data sources and transform it (or not) before move it to data warehouse or analytics services. 
<pre>
- The process of collect data, transform it (apply filters, clean it...) and move it to data warehouses it is call <b>ETL</b> (Extract - Transform - Load)
- The process of collect data, and move it to data warehouses before transform it it is call <b>ELT</b> (Extract - Load - Transform)
</pre>

### Azure Data Factory components
- **Pipelines:** logical grouping of activities that perform one unit of work 
- **Activities:** represent a single processing step in the pipeline.  
  For example: Copy Activity (Activity that only copies data from a data source to another) or Get Metadata Activity (Activity that gets metadata from files)
- **Datasets:** represents the data structured selected from a data source. Also points to a specific subset of data in the data source
- **Linked Services:** represents the connection information to link external services (like data sources or compute resources)
- **Data flows:** activity that represents the data transformation process. It contains a group of steps defined by the user for process the data
- **Integration runtimes:** compute resources used for execute data flows or execute other kind of activities

## Create Azure Data Factory Pipeline
1. Register Linked services  
   First we need to register the Azure Blob Storage and Snowflake Database as data sources
2. Create the datasets
   - One dataset that points to the json data in the Blob Storage
   - Other dataset that points to the target table in the Snowflake Database
3. Create a Data Flow
   For copy the json data to the Snowflake DB, first we need to transform it. We do it throw a Data Flow that has 3 steps:
   - Get the json data from the Blob dataset
   - Transform the json data to table rows using the Flatten function
   - Copy the transformed data to the Snowflake dataset
4. Create a pipeline and add the Data Flow Activity
5. Publish and execute the pipeline
6. Monitor result
