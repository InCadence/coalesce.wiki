This implementation connects to a Postgres datastore.

## Artifact
    <artifact>
        <groupId>com.incadencecorp.coalesce.framework.persistance</groupId>
        <artifactId>persister-derby</artifactId>
        <version>...</version>
    </artifact>

## Blueprint Example
### Feature
    persister-derby-feature

### Bean
    <bean id="persister" 
        class="com.incadencecorp.coalesce.framework.persistance.derby.DerbyPersistor">
    </bean>
