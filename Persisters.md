The persister APIs are used for abstracting code away from the data stores. This way the Coalesce data model is not dependent on the backend storage of the data. 

## Enabling Persisters
To add a persister to your coalesce project use the Manager Interface. To add a persister, simply paste in the <bean /> xml. To edit a persister, simply click on the node, and select edit. Remember IDs are unique throughout the xml document, and our interface will automatically replace the default with the xml you enter. 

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

[[ Cosmos ]]

[[ Mongo]]

## Search API (ICoalesceSearchPersister)

Persisters that implement this API have the capability to execute queries and return result sets. Typically this also means they will be able to handle registering templates which creates unique features that the queries execute against. 

### Implementations

[[ PostGres ]]

[[ Accumulo ]]

[[ Neo4j ]]

[[ Derby ]]

[[ ElasticSearch ]]

[[ Cosmos ]]

[[ Mongo]]

## Capabilities



## Filters