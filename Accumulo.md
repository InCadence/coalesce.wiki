This implementation connects to a Accumulo datastore.

## Artifact
    <artifact>
        <groupId>com.incadencecorp.coalesce</groupId>
        <artifactId>coalesce-framework-persister-accumulo</artifactId>
        <version>...</version>
    </artifact>

## Blueprint Example
### Feature
    persister-accumulo-feature

### Bean
    <bean id="accumulo" 
        class="com.incadencecorp.coalesce.framework.persistance.accumulo.AccumuloPersistor">
        <argument>
            <bean class="com.incadencecorp.coalesce.framework.persistance.ServerConn">
                <property name="database" value="..." />
                <property name="serverName" value="..." />
                <property name="user" value="${Username}" />
                <property name="password" value="${Password}" />
            </bean>
        </argument>
    </bean>

## Useful Commands

### Table Scans

    accumulo shell -u <username>
    scan -t Coalesce
    scan -t CoalesceTemplates

### List Features

    ./opt/bin/geomesa get-type-names -c CoalesceSeach -i LocalDev -z LocalDeveloper -u <username> -p <password>

### Drop Tables

    accumulo shell -u <username> -p <password>
    deletetable -f -p Coalesce.*
