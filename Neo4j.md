This implementation connects to a Neo4j datastore.

## Artifact
    <artifact>
        <groupId>com.incadencecorp.coalesce</groupId>
        <artifactId>coalesce-framework-persister-neo4j</artifactId>
        <version>...</version>
    </artifact>

## Blueprint Example
### Feature
    persister-neo4j-feature

### Bean
    <bean id="neo4j"
        class="com.incadencecorp.coalesce.framework.persistance.neo4j.Neo4jSearchPersister">
        <property name="connectionSettings">
            <bean class="com.incadencecorp.coalesce.framework.persistance.ServerConn">
                <property name="serverName" value="${Server IP}" />
                <property name="portNumber" value="7474" />
                <property name="user" value="${Username}" />
                <property name="password" value="${Password}" />
            </bean>
        </property>
        <property name="includeXml" value="true" />
    </bean>