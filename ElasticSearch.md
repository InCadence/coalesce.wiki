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

    <bean id="persister" class="com.incadencecorp.coalesce.framework.persistance.elasticsearch.ElasticSearchPersistorSearch" >
        <argument>
            <map>
                <entry key="elastic.isAuthoritative" value="true"/>
                <entry key="elastic.clustername" value="elasticsearch"/>
                <entry key="elastic.hosts" value="host.docker.internal:9300"/>
                <entry key="elastic.http.host" value="host.docker.internal"/>
                <entry key="elastic.http.port" value="9200"/>
                <entry key="elastic.datastore.cache.enabled" value="false"/>
                <entry key="ssl.enabled" value="false"/>
                <entry key="ssl.reject_unauthorized" value="true"/>
            </map>
        </argument>
    </bean>

The keystore and truststore locations need to be set in etc/system.properties for SSL support. 

    javax.net.ssl.keyStore=etc/pki/keystore.jks
    javax.net.ssl.keyStorePassword=

    javax.net.ssl.trustStore=etc/pki/truststore.jks
    javax.net.ssl.trustStorePassword=

For running outside of Karaf you also have the following properties available which will override the above system properties. (Does not work inside Karaf)

    <entry key="ssl.keystore" value="etc/pki/keystore.jks"/>
    <entry key="ssl.keystore.password" value=""/>
    <entry key="ssl.truststore" value="etc/pki/truststore.jks"/>
    <entry key="ssl.truststore.password" value=""/>

## Index Configuration

When registering templates you can override default settings by including [parameters](https://www.elastic.co/guide/en/elasticsearch/reference/5.4/indices-create-index.html) prefixed with <code>elastic.index.settings.default.</code> as an entry in the map passed into the constructor. Example: 


    elastic.index.settings.default.number_of_shards=40
    elastic.index.settings.default.number_of_replicas=2
    elastic.index.settings.default.refresh_interval=1s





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

    curl -X GET "localhost:9200/_cat/indices/coalesce*?v"

Delete Coalesce Indexes

    curl -X DELETE "localhost:9200/coalesce*"

### Mass Ingest

It is recommended to increase the refresh interval when doing a huge ingest. This can be done using this command: 

    curl -XPUT https://localhost:9200/coalesce/_settings -H 'content-type: application/json' -d '{"index" : {"refresh_interval" : "-1", "number_of_replicas" : 0}}'

https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-update-settings.html

## Troubleshooting

To turn up debugging add this to the log4j
   
    log4j.category.tracer=TRACE
    
