# Pipeline: Azure Blob storage to Snowflake
Create a pipeline in Azure Data Factory that copy JSON data from Azure Blob storage to Snowflake SQL table.

This is a simple pipeline that only counts with only a few steps:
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

## Create the Azure Data Factory Pipeline

