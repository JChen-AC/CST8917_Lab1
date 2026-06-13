# CST8917 Lab 1: Create and Deploy Your First Azure Function

**Student Name**: Joshua Chen

**Student ID**: 041280453

**Course**: CST8917 Serverless Applications

**Semester**: Spring 2026

---

## STEP 11.1

### Azure Cosmo DB 
#### What is it? 
Azure Cosmos DB is managed NoSQL, relational and vector database. Thas is scalable and globally distributed. And will automatically handle the management, updates and patching of the databases. While also providing support multiple database models. 

##### Resources used: 
- https://learn.microsoft.com/en-us/azure/cosmos-db/overview 
- https://www.pulumi.com/blog/when-to-use-azure-cosmos-db/

#### What data models does it support?
The models that Azure Cosmos DB support are:
- NoSQL
- MongoDB
- Apache Cassandra
- Apache Gremlin
- Table
- PostgreSQL

##### Resources used: 
- https://learn.microsoft.com/en-us/azure/cosmos-db/

#### What is serverless tier?
The serverless tier is a cheap option offered by Microsoft. It is to handle workloads with low traffic and intermittent burst of demand. Where you are only charged for database operation and consumed storage with no minimum for operations and storage. 

##### Resources used: 
- https://azure.microsoft.com/en-us/pricing/details/cosmos-db/serverless/

### Azure Table Storage
#### What is it? 
Azure Table Storage is a NoSQL service using key-value schema. Providing high availability and scalability 

##### Resources used: 
-  https://www.hurix.com/blogs/choosing-the-right-azure-database-a-head-to-head-comparison-of-cosmos-db-and-table-storage/
- https://learn.microsoft.com/en-us/azure/storage/tables/table-storage-overview

#### How does it differ from Cosmo DB?

Azure Table Storage differs to Azure Cosmos DB in the following ways
- throughput
    Azure table storage has a max limit of 20,000 operaations per second. 
    While Azure CosmoDB has no limit and can support over 10 million operations per second

- Global Distribution
    Azure table only allows you to store a read write copy in one region and a read only copy in a second region. 
    Azure CosmoDB offers the ability to globally distribute copies of the database 

- indexing 
    Azure table only allows partition key and row key meaning to access a single column's value you still have to read the whole role. 
    Azure CosmoDB offers indexing on all properties and meaning each individual column can be queries without having to load the full row.

- latency
    Azure table has higher latency with no upper limits on it 
    Azure Comso DB has lower latency measuring in milliseconds. 

##### Resources used:
- https://learn.microsoft.com/en-us/azure/cosmos-db/table/support?toc=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Fstorage%2Ftables%2Ftoc.json&bc=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Fbread%2Ftoc.json
- https://www.hurix.com/blogs/choosing-the-right-azure-database-a-head-to-head-comparison-of-cosmos-db-and-table-storage/

#### When is it appropriate
Azure Table storage is better for simple and not complex queries and tables.  Where you want low cost, but also offer simpler and less queries. 

##### Resources used:
- https://www.hurix.com/blogs/choosing-the-right-azure-database-a-head-to-head-comparison-of-cosmos-db-and-table-storage/


### Azure SQL Database
#### What is it?
Azure SQL Database is a fully managed SQL databse that handles most database management function like upgrading, patching, backups and monitoring. OFfering high availability and scalability. It supports muiltiple models including both relational and non-relational data like vector, graph, JSON, XML, spatial data and key-value pairs. 

#### When would you choose SQL over NoSQL?
You would use SQL when you have structured relational data. That has complex queries due to these relationships.

You would choose to use SQL over NoSQL when the data being stored is structured and has relationships between its data points. Where theses data points can be divided into separated tables and related to one another. 


### Azure Blob Storage
#### Can it be used as a database?

Yes Azure Blob Storage can act as a database, but does not offer a true dedicated replacement 

#### What are the trade-offs?
THe main trade off of using an Azure Blob Storage is the lack of queries that can be executed on the data. As the Azure Blob Storage will only store the data within the files and offers no true method to query the datapoints natively. You would have to read all the data and then query them after the data is loaded. Since it does not offer quering capabilities it also means that Azure Blob storage is much slower when trying to read and access data, especially if you are running queries on the data or filtering it as you would have to preload all the data then apply the filter after quering everyhting. Although the positives are the cost, as the Azure Blob Storage cost less to scale than Azure databases services. 

## STEP 11.2

### Data structure 
#### Your analysis results are JSON. Which database handles JSON Natrually?
The following databases can handle JSON naturally, 
- Azure Blob Storage
- Azure Cosmos DB
- Azure SQL database

### Cost
#### Which options have free tier or serverless pricin suitable for students
- The following has the free tier options
    - Azure SQL Database
    - Azure Cosmos DB (for a throughput database)
    - Azure Blob Storage 

- The following has a serverless tier
    - Azure Cosmos DB 

### Complexity 
#### How much set up is required? Do you need to define schema?

##### Azure Cosmos DB 
Azure Cosmos DB has little set up requirements, with the only set up being to create the database and the container. It does not require a schema since it is mainly a NoSQL database
##### Azure Blob Storage
Azure Blob Storage also requires little set up, with the only set up being creating the container to store the information. It does not require a schema because it just stores files 
##### Azure SQL Database
Azure SQL Database has the most set up requirements. A SQL schema must first be defined and a table must be created using it. 
##### Azure Table Storage 
Azure Table Storage also does not have much set up, nor does it require a pre-defined schema. 

### Scalability
#### Does it align with serverless principles?

The serverless principles are
1) Don't manage or provision servers
2) Pay only for what you use
3) Automatically scales
4) Stateless by design
5) Event Driven
6) Implicitly Fault-Tolerant 

All four services do align mostly with the serverless principle, as they are all managed services (PaaS) meaning that the client/developer doesn't have to worry about the server infrastructure.
They all have the option for pay per usage as a billing option. They all scale based on demand, which is mostly scale to fit all storage. They have some fault tolerance built into them, with redundancy options available. Although Azure Table Storage has the least redudancy options available with only one other read only copy of data in a different region. Where they fall short of the serverless principle is that Stateless by design as they are all persisten storage services. Meaning that by their nature they cannot be stateless as stateless requires the service to lose/not keep any of the data that is used during the execution. They are also all not really event driven as they are persistent storage services and are mainly a d=place to store data. They only respond to data queries to access, update or delete the data. 

##### Resources used:
- https://www.serverless.com/guides/what-is-serverless
- https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/general-design-principles.html

### Python SDK
#### Is there good Python support for Azure Functions integration?
All four resources do have Python support for integration.
| Azure source | Python support |
| ----- | ----- |
| Azure Cosmos DB | [azure-cosmos](https://learn.microsoft.com/en-us/azure/cosmos-db/sdk-python) |
| Azure SQL Database | [pyodbc](https://pypi.org/project/pyodbc/)|
| Azure Storage Table | [azure-data-tables](https://learn.microsoft.com/en-us/python/api/overview/azure/data-tables-readme?view=azure-python) |
| Azure Blob Storage | [azure-storage-blob](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-python?tabs=managed-identity%2Croles-azure-portal%2Csign-in-azure-cli&pivots=blob-storage-quickstart-scratch) |

### Query Capabilities
#### Do you need to query historical results? How complex are your queries?
Yes, historical results need to be queried from the GetAnalysisHistory route. The query for it is not complex as it just queries the database and gets specific properties in the table. 

## STEP 11.3
### Your Choice
The storage service chosen was Azure Cosmos DB 

### Justification

The reason for this choice was primarily data type as the data ebing stored within it are json data being sent over http request. As such it is not suited for Azire SQL Database or Blob Storage. As the ability to query the data is also a requirement. Additionally the data being stored is too complex for Azure Table Storage as it container name value keys within name value keys leadning to the possibility of data leakage and insecure site. Finally the cost and speed are better for the Azure Cosmos DB when compared to the Azure Table Storage especially for the data type bing stored. 

### Alternatives Considered

An alernateive service that was considered was Azure Table Storage due to the nature of the data being stored. However table storage apparently do not ahndle complex json data well. 

### Cost Considerations

As previously stated, cost was ca consideraton when choosing the option and Azure Cosmos DB was chosen because it had the best price when it comes down to the data being stored and the other functionality needed for it to work (ex indexing the columns). Assitionally it had the best price for the type and complexity of the data being stored.
##### Resources used:
- https://www.pulumi.com/blog/when-to-use-azure-cosmos-db/ 