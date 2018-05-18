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

    <bean id="persister" class="com.incadencecorp.coalesce.framework.persistance.elasticsearch.ElasticSearchPersistor">
        <argument>
            <map>
                <entry key="elastic.isAuthoritative" value="true"/>
                <entry key="elastic.clustername" value="elasticsearch"/>
                <entry key="elastic.hosts" value="localhost:9300"/>
                <entry key="ssl.enabled" value="false"/>
                <entry key="ssl.keystore" value=""/>
                <entry key="ssl.keystore.password" value=""/>
                <entry key="ssl.truststore" value=""/>
                <entry key="ssl.truststore.password" value=""/>
            </map>
        </argument>
    </bean>

## Docker

https://hub.docker.com/_/elasticsearch/

### Initial

    docker pull elasticsearch:5.4.0
    docker run --name rbcf-elasticsearch -p 9200:9200 -p 9300:9300 -d elasticsearch:5.4.0 -E "http.host=0.0.0.0" -E "transport.host=0.0.0.0"
    docker pull kibana:5.4.0
    docker run --name rbcf-kibana --link rbcf-elasticsearch:elasticsearch -p 5601:5601 -d kibana:5.4.0
    
### Run

    docker container ls -a
    docker start <kibana:5.4.0 ID> <elasticsearch:5.4.0 ID>

### Verify

    http://localhost:5601/app/kibana
    curl 'http://localhost:9200/?pretty'

### Commands

List Indexes

    curl -X GET "localhost:9200/_cat/indices?v"

Delete Coalesce Indexes

    curl -X DELETE "localhost:9200/coalesce*"
    
