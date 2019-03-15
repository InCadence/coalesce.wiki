# Synchronizer's Operations

## Overview

Operations are executed on a CachedResultSet which is provided by the [Driver](Drivers). 

##### Source

Sets the source used to obtain entities.

##### Target

Sets the target(s) that the results of this operation should be stored.

##### [Handler](Handlers)

Sets the handler in the event of an exception.

## Copy Operation

This implementation copies entities from the source to the target(s).

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.operations.window | Integer | 100 |  Determines the number of keys that can be processed by a Operation's single task. |

##### Example

<pre-formatted>

    <bean id="postGres" class="com.incadencecorp.coalesce.framework.persistance.postgres.PostGreSQLPersistorExt">
        <property name="connectionSettings">
            <bean class="com.incadencecorp.coalesce.framework.persistance.ServerConn">
                <property name="database" value="DSS_SNAPSHOT" />
                <property name="portNumber" value="5444" />
                <property name="serverName" value="dbsp3" />
                <property name="user" value="enterprisedb" />
                <property name="password" value="enterprisedb" /> 
            </bean>
        </property>
        <property name="schema" value="coalesce" />
    </bean>

    <bean id="neo4j" class="com.incadencecorp.coalesce.framework.persistance.neo4j.Neo4JPersistor">
        <property name="connectionSettings">
            <bean class="com.incadencecorp.coalesce.framework.persistance.ServerConn">
                <property name="portNumber" value="7474" />
                <property name="serverName" value="dbsp3" />
            </bean>
        </property> 
    </bean>

    <bean id="gsa" class="com.lmco.omega.dss.util.gsa.GSAPersistorImpl" />

    <bean class="com.incadencecorp.coalesce.synchronizer.service.operations.CopyOperationImpl" >
        <property name="name" value="Copy Operation" />
        <property name="source" ref="postGres" />
        <property name="target">
            <array> 
                <ref component-id="neo4j"/>
                <ref component-id="gsa"/>
            </array>
        </property>
        <property name="handler">

            ...

        </property>
    </bean> 

</pre-formatted>

## Record Operation

This implementation writes the keys of entities that need to be updated to a file system.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.directory | String | null | Specifies a directory the scanner can use. This can either be absolute "file:/..." or relative from System.getProperty("user.dir"). |
| com.incadencecorp.subdirlen| Integer | 0 | When creating filenames from UUIDs this determines the sub-directory which is based of the first X characters of the UUID.|

##### Example

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.operations.RecordOperationImpl" >
        <property name="name" value="Record Operation" />
        <property name="target">
            <array> 
                <ref component-id="..."/>
            </array>
        </property>
        <property name="properties" > 
            <map>
                <entry key="com.incadencecorp.operations.window" value="4" />
                <entry key="com.incadencecorp.directory" value="tmp/updating" />
                <entry key="com.incadencecorp.subdirlen" value="2" />
            </map> 
        </property>
    </bean> 

</pre-formatted>

## Update Operation

This implementation attempts to update entities that are out of date.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.operations.dryrun | Boolean | false | Specifies whether to persist the entity after applying updates. |

##### Example

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.operations.UpdateVersionOperationImpl" >
        <property name="name" value="Update Operation" />
        <property name="source" ref="..." />
        <property name="target">
            <array> 
                <ref component-id="..."/>
            </array>
        </property>
        <property name="properties" > 
            <map>
                <entry key="com.incadencecorp.operations.window" value="4" />
                <entry key="com.incadencecorp.operations.dryrun" value="false" />
            </map> 
        </property>
        <property name="handler">
            <bean class="com.incadencecorp.coalesce.handlers.FileExceptionHandlerImpl">
                <property name="properties" > 
                    <map>
                        <entry key="com.incadencecorp.directory" value="tmp/errors" />
                        <entry key="com.incadencecorp.subdirlen" value="2" />
                    </map>  
                </property>
            </bean>
        </property>
    </bean>


</pre-formatted>

## Exception Operation

This implementation will always throw an Exception for testing error handling.

## [Delete Operation](DeleteOperation)

This implementation deletes entities from the the target(s).



