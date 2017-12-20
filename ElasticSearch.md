This implementation connects to a Postgres datastore.

## Artifact
    <artifact>
        <groupId>com.incadencecorp.coalesce.framework.persistance</groupId>
        <artifactId>persister-elasticsearch</artifactId>
        <version>...</version>
    </artifact>

## Blueprint Example
### Feature
    persister-elasticsearch-feature

### Bean
    <bean id="persister" 
        class="com.incadencecorp.coalesce.framework.persistance.elasticsaearch.ElasticSearchPersistor">
    </bean>

## Docker

https://hub.docker.com/_/elasticsearch/

    docker pull elasticsearch
    docker run -d elasticsearch