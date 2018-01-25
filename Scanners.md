# Synchronizer's Scanners

## Overview

Scanners based on some criteria create CachedResultSets for [[Drivers]] to perform operations on.

    <bean id="driver" class="com.incadencecorp.coalesce.synchronizer.service.drivers.IntervalDriverImpl" init-method="setup" >
        <property name="scan">
            <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">

                ...

            </bean>
        </property>
   
        ...

    </bean>

## CQL Scanner

This implementation looks for matches to the CQL which is either passed in as a parameter or read from the configured property loader. Setting the last CQL parameter will overrides the property loader.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.scanner.cql | String | 0 |  CQL String for filtering the results. |

##### Example

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.CQLScanImpl" init-method="setup">
        <property name="name" value="Last Modified Scan" />
        <property name="source" ref="postGres" />
        <property name="propertyLoader">
            <bean class="com.incadencecorp.coalesce.synchronizer.api.common.PropertyLoader">
                <argument ref="connector" />
                <argument value="dss-config.properties" />
            </bean>
        </property>
    </bean>

You can place the parameters within the property file specified by the PropertyLoader or you can pass them in directory through the properties setter. 

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">
        ...
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.scanners.lastscan" value="2017-07-9T12:00:00.000Z" />
                <entry key="com.incadencecorp.scanners.cql" value="\"coalesceentity.name\"=\"unit_test\"" />
            </map>
        </property>
    </bean>

## After Last Modified Scanner

This implementation looks for changes after a given DateTime which is either passed in as a parameter or read from the configured property loader. Setting the last scanned parameter will overrides the property loader.
 
After a successful scan it records the start time of that scan and sequential scans will be from the last successful. If the property loader is configured the last successful scan is persisted between restarts.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.scanner.lastscan | DateTime | null |  Last time the scan successfully completed. |
| com.incadencecorp.scanner.days | Integer | 0 |  Number of days since the last scan to confine the scanner to a time period. 0 = infinite. |
| com.incadencecorp.scanner.cql | String | 0 |  CQL String for filtering the results. |

##### Example

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">
        <property name="name" value="Last Modified Scan" />
        <property name="source" ref="postGres" />
        <property name="propertyLoader">
            <bean class="com.incadencecorp.coalesce.synchronizer.api.common.PropertyLoader">
                <argument ref="connector" />
                <argument value="dss-config.properties" />
            </bean>
        </property>
    </bean>

You can place the parameters within the property file specified by the PropertyLoader or you can pass them in directory through the properties setter. 

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">
        ...
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.scanners.lastscan" value="2017-07-9T12:00:00.000Z" />
                <entry key="com.incadencecorp.scanners.days" value="10" />
            </map>
        </property>
    </bean>

## After Last Modified Scanner v2

This implementation looks for changes after a given DateTime which is either passed in as a parameter or read from the configured property loader. Setting the last scanned parameter will overrides the property loader.
 
After a successful scan it records the start time of that scan and sequential scans will be from the last successful. If the property loader is configured the last successful scan is persisted between restarts.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.scanner.lastscan | DateTime | null |  Last time the scan successfully completed. |
| com.incadencecorp.scanner.cql | String | 0 |  CQL String for filtering the results. |
| com.incadencecorp.scanner.max| Intger | 0 |  Max results / scan. |

##### Example

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl2" init-method="setup">
        <property name="name" value="Last Modified Scan" />
        <property name="source" ref="postGres" />
        <property name="propertyLoader">
            <bean class="com.incadencecorp.coalesce.synchronizer.api.common.PropertyLoader">
                <argument ref="connector" />
                <argument value="dss-config.properties" />
            </bean>
        </property>
    </bean>

You can place the parameters within the property file specified by the PropertyLoader or you can pass them in directory through the properties setter. 

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">
        ...
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.scanners.lastscan" value="2017-07-9T12:00:00.000Z" />
                <entry key="com.incadencecorp.scanners.max" value="200" />
            </map>
        </property>
    </bean>

## File Scanner

This implementation checks a directory for files that have been created where the filename is the entity's key. You can pair this with the FileHandlerImpl.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.directory | String | null | Specifies a directory the scanner can use. This can either be absolute "file:/..." or relative from System.getProperty("user.dir"). |

##### Example

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.FileScanImpl" init-method="setup">
        <property name="name" value="File Scan" />
        <property name="parameters">
            <map>
                <entry key="com.incadencecorp.directory" value="/home/evans_home/n78554/fsd-workspace/karaf/instances/DSS-Synchronizer/errors" />
            </map>
        </property>
    </bean>

