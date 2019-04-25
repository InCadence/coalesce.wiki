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

### List Tables

    accumulo shell -u <username> -p '<password>'
    tables

### Table Scans

    accumulo shell -u <username> -p '<password>'
    scan -t Coalesce
    scan -t CoalesceTemplates

### List Features

    /opt/geomesa/bin/geomesa get-type-names -c CoalesceSearch -i oedl -z zookeeper -u <username> -p <password>

### Describe Schema

    /opt/geomesa/bin/geomesa describe-schema -c CoalesceSearch -i oedl -z zookeeper -u <username> -p <password> -f coalesceentity

### Remove Schema

    /opt/geomesa/bin/geomesa remove-schema -c CoalesceSearch -i oedl -z zookeeper -u <username> -p <password> -f query

### Drop Tables

    accumulo shell -u <username> -p '<password>'
    deletetable -f -p Coalesce.*

## Start Tablet Server

    systemctl start accumulo-tserver

## Start Name Node

   systemctl start hadoop-hdfs-namenode
