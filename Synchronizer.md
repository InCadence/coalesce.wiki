# Synchronizer

## Overview

This service's primary role was establishing data consistency between two or more data stores by automatically propagating changes from an authoritative data store to non-authoritative store(s). This function has been extended by adding additional operations which perform additional processing on the data.

## Components

The Synchronizer service is made up of one or more driver component(s) that will trigger scans based on some event. Scans produce a result set that the drivers perform one or more operation(s) on in sequential order. 

### [[Drivers]]

### [[Scanners]]

### [[Operations]]

### [[Handlers]]

## Configuration Example

The Synchronizer is designed to run in Apache Karaf and be wired together by the use of a blueprint. The following example will walk you through how to set up a Synchronizer to copy an entity from one directory to another. This wont be very useful real world but will illustrate how it works. A real world example would be to replace the file persisters with Postgres, Neo4j, etc... 

Lets get started! First we need to create our blueprint and place it in the deploy folder of our Karaf container. 

    <blueprint xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0" 
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	   xmlns:jaxws="http://cxf.apache.org/blueprint/jaxws" 
	   xmlns:wsa="http://cxf.apache.org/ws/addressing"
	   xmlns:http="http://cxf.apache.org/transports/http/configuration" 
	   xmlns:cxf="http://cxf.apache.org/blueprint/core" 
	   xmlns:sec="http://cxf.apache.org/configuration/security"
	   xsi:schemaLocation="
                http://www.osgi.org/xmlns/blueprint/v1.0.0 
                http://www.osgi.org/xmlns/blueprint/v1.0.0/blueprint.xsd  
                http://cxf.apache.org/transports/http/configuration  
                http://cxf.apache.org/schemas/configuration/http-conf.xsd  
                http://cxf.apache.org/blueprint/jaxws 
                http://cxf.apache.org/schemas/blueprint/jaxws.xsd 
                http://cxf.apache.org/blueprint/core 
                http://cxf.apache.org/schemas/blueprint/core.xsd">
    </blueprint>

Next we need to create the service which will reference myDriver. You can specify multiple drivers to be executed is desired. 

    <bean id="service" class="com.incadencecorp.coalesce.synchronizer.service.SynchronizerService" init-method="start" destroy-method="stop">
        <property name="drivers">
            <array>
                <ref component-id="myDriver" />
            </array>
        </property>
    </bean>

Now lets configure our driver which will run every 60 seconds after a 30 second delayed start. We will also allocate 100 threads to execute myOpertion.

    <bean id="myDriver" class="com.incadencecorp.coalesce.synchronizer.service.drivers.IntervalDriverImpl" init-method="setup">
        <property name="name" value="Driver" />
        <property name="scan" ref="myScanner" />
        <property name="operations">
            <array>
                <ref component-id="myOperation" />
            </array>
        </property>
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.driver.interval" value="60" />
                <entry key="com.incadencecorp.driver.intervalunits" value="SECONDS" />
                <entry key="com.incadencecorp.driver.threads" value="100" />
                <entry key="com.incadencecorp.driver.delay" value="30" />
            </map>
        </property>
    </bean>

Next we will configure a scanner which will scan the folder db1 (relative to the KARAF_BASE) for newly created entities which will be passed on to our operations. It will read 10 (configurable) entities at a time for processing.

    <bean id="myScanner" class="com.incadencecorp.coalesce.synchronizer.service.scanners.FileScanImpl" init-method="setup">
        <property name="name" value="Scanner" />
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.directory" value="db1" />
                <entry key="com.incadencecorp.blocksize" value="10" />
            </map>
        </property>
    </bean>

Next lets configure myOperation to take the results of myScanner and write them to db2 processing 4 entities per thread.

    <bean id="myOperation" class="com.incadencecorp.coalesce.synchronizer.service.operations.CopyOperationImpl">
        <property name="name" value="Operation" />
        <property name="source" ref="db1" />
        <property name="target">
            <array>
                <ref component-id="db2" />
            </array>
        </property>
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.operations.window" value="4" />
            </map>
        </property>
    </bean>

Finally lets configure the persisters for accessing db1 and db2. We will specify the directory and tell it to create sub-directory with the first two characters of the entity's key. 

    <bean id="db1" class="com.incadencecorp.coalesce.framework.persistance.FilePersistorImpl">
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.directory" value="db1" />
                <entry key="com.incadencecorp.subdirlen" value="2" />
            </map>
        </property>
    </bean>

    <bean id="db2" class="com.incadencecorp.coalesce.framework.persistance.FilePersistorImpl">
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.directory" value="db2" />
                <entry key="com.incadencecorp.subdirlen" value="2" />
            </map>
        </property>
    </bean>

Next create the directory db1 and db2 and lets test our service! Start up Karaf and once the blueprint is loaded create an entity and place it's XML into db1. Once the driver's interval triggers the entity will be copied to db2 under a sub-directory matching the first two characters of the entity's key. Congratulation on completing your first Synchronizer service!! 

You can swap out any of the components with some of the other implementations to get the behavior you need such as synchronizing Neo4j with a Postgres DB. You can also add error handling so instead of throwing an exception it will fail silently logging the issue which can be retried at a later date. 

Another trick if you want to filter the objects being transferred you can use the wrapper. This example will filter out all Metric objects. 
 
    <bean id="db2Filter" class="com.incadencecorp.coalesce.framework.persistance.CoalescePersisterWrapper">
        <argument>
            <ref component-id="db2" />
        </argument>
        <argument value="true" />
        <argument>
            <array>
                <bean class="com.incadencecorp.coalesce.framework.persistance.ObjectMetaData">
                    <argument value="*" />
                    <argument value="Metrics" />
                    <argument value="*" />
                    <argument value="*" />
                </bean>
            </array>
        </argument>
    </bean>

## Docker Example

1.  docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 192.168.11.3:8083/coalesce-karaf:0.0.31-SNAPSHOT
1. docker run --name coalesce2 -p 0.0.0.0:8282:8181 -p 127.0.0.1:8102:8101 192.168.11.3:8083/coalesce-karaf:0.0.31-SNAPSHOT
1. Open http://localhost:8181/manager
1. Load Syncrhonizer.xml
1. Select RESTPersisterImpl
1. Click Edit
1. Change Localhost to your local IP
1. Click Save
1. Open http://localhost:8181/entityeditor/
1. Create new entity
1. Click Save and copy the key
1. Wait about a minute
1. Open http://localhost:8282/entityeditor/
1. Load the key
