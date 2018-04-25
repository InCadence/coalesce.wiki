The persister APIs are used for abstracting code away from the data stores. This way the Coalesce data model is not dependent on the backend storage of the data. 

## CRUD API (ICoalescePersister)

Persisters that implement this API have basic capability to store and retrieve entities from a data store. 

### Implementations

[[ CoalescePersisterWrapper ]]

[[ PostGres ]]

[[ Accumulo ]]

[[ Neo4j ]]

[[ Derby ]]

[[ File ]]

[[ ElasticSearch ]]

[[ REST ]]

## Search API (ICoalesceSearchPersister)

Persisters that implement this API have the capability to execute queries and return result sets. Typically this also means they will be able to handle registering templates which creates unique features that the queries execute against. 

### Implementations

[[ PostGres ]]

[[ Accumulo ]]

[[ Neo4j ]]

[[ Derby ]]

[[ ElasticSearch ]]

## Capabilities



## Filters