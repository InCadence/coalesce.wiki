# Accumulo

This implementation connects to a Accumulo datastore.

## Artifact
    <artifact>
        <groupId>com.incadencecorp.coalesce</groupId>
        <artifactId>coalesce-framework-persister-accumulo</artifactId>
        <version>...</version>
    </artifact>

## Blueprint Example
    <bean id="accumulo" 
        class="com.incadencecorp.coalesce.framework.persistance.accumulo.AccumuloPersistor">
        <property name="connectionSettings">
            <bean class="com.incadencecorp.coalesce.framework.persistance.ServerConn">
                <property name="database" value="coalesce" />
                <property name="serverName" value="..." />
                <property name="user" value="..." />
                <property name="password" value="..." />
            </bean>
        </property>
    </bean>
