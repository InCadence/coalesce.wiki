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

### Initial

    docker pull elasticsearch:5.4.0
    docker run --name rbcf-elasticsearch -p 9200:9200 -p 9300:9300 -d elasticsearch:5.4.0 -E "http.host=0.0.0.0" -E "transport.host=127.0.0.1"
    docker pull kibana:5.4.0
    docker run --name rbcf-kibana --link rbcf-elasticsearch:elasticsearch -p 5601:5601 -d kibana:5.4.0
    
### Run

    docker container ls -a
    docker start <kibana:5.4.0 ID> <elasticsearch:5.4.0 ID>

### Verify

    http://localhost:5601/app/kibana
    curl 'http://localhost:9200/?pretty'
