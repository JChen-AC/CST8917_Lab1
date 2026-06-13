# CST8917 Lab 1: Create and Deploy Your First Azure Function

**Student Name**: Joshua Chen

**Student ID**: 041280453

**Course**: CST8917 Serverless Applications

**Semester**: Spring 2026

---

## Demo Video

| Description | Link|
|-----|-----|
| Demo file | [DEMO.md](DEMO.md) |
| Youtube link | [https://youtu.be/RCRKdMLomi4](https://youtu.be/RCRKdMLomi4) |

## Descriptions

### Database Choice

Link to file : [Database choice](DATABASE_CHOICE.md)

#### Your Choice
The storage service chosen was Azure Cosmos DB. 

#### Justification

The reason for this choice was primarily data type as the data ebing stored within it are json data being sent over http request. As such, it is not suited for Azure SQL Database or Blob Storage. As the ability to query the data is also a requirement. Additionally, the data being stored is too complex for Azure Table Storage as it contains nested name-value pair keys. Finally, the cost and speed are better for the Azure Cosmos DB when compared to the Azure Table Storage, especially for the data type bing stored. 

#### Alternatives Considered

An alternative service that was considered was Azure Table Storage due to the nature of the data being stored. However, table storage apparently does not handle complex JSON data well. 

#### Cost Considerations

As previously stated, cost was ca consideraton when choosing the option, and Azure Cosmos DB was chosen because it had the best price when it comes down to the data being stored and the other functionality needed for it to work (ex indexing the columns). Additionally, it had the best price for the type and complexity of the data being stored.
##### Resources used:
- https://www.pulumi.com/blog/when-to-use-azure-cosmos-db/ 


### Requirements 

azure-functions
azure-cosmos

### Environment Variables
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "DATABASE_CONNECTION_STRING": DATABASE_CONNECTION_STRING,
    "DATABASE_NAME":"history_db",
    "COSMO_CONTAINER_NAME":"history_con"

## Linked Repos

Link to the Function Project repository : https://github.com/JChen-AC/CST8917_Lab1_Function