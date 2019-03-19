# Synchronizer's Scanners

## Overview

Scanners based on some criteria create CachedResultSets for [[Drivers]] to perform operations on. Configuration is done by setting the properties directly in the blueprint or externally using the PropertyLoader as the example below shows.

    <bean id="driver" class="com.incadencecorp.coalesce.synchronizer.service.drivers.IntervalDriverImpl" init-method="setup" >
        <property name="scan">
            <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">
                <property name="name" value="myScanner" />
                <property name="source" ref="persister" />
                <property name="propertyLoader">
                    <bean class="com.incadencecorp.coalesce.synchronizer.api.common.PropertyLoader">
                        <argument ref="connector" />
                        <argument value="scanner.properties" />
                    </bean>
                </property>
            </bean>
        </property>
   
        ...

    </bean>

## CQL Scanner

This implementation looks for matches to the CQL which is either passed in as a parameter or read from the configured property loader. Setting the last CQL parameter will overrides the property loader.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.scanners.cql | String | 0 |  CQL String for filtering the results. |
| com.incadencecorp.scanners.max| Integer | 0 |  Max results / scan. |

##### Example

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.CQLScanImpl" init-method="setup">
        <property name="name" value="CQL Scan" />
        <property name="source" ref="persister" />
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.scanners.cql" value="&quot;coalesceentity.name&quot; = 'unit_test'" />
            </map>
        </property>
    </bean>

## After Last Modified Scanner (Deprecated)

This implementation looks for changes after a given DateTime which is either passed in as a parameter or read from the configured property loader. Setting the last scanned parameter will overrides the property loader.
 
After a successful scan it records the start time of that scan and sequential scans will be from the last successful. If the property loader is configured the last successful scan is persisted between restarts.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.scanners.cql | String | null |  CQL String for filtering the results. |
| com.incadencecorp.scanners.lastscan | DateTime | null |  Last time the scan successfully completed. |
| com.incadencecorp.scanners.window | Integer | 0 |  Number of days since the last scan to confine the scanner to a duration. 0 = infinite. |

##### Example

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl" init-method="setup">
        <property name="name" value="Last Modified Scan" />
        <property name="source" ref="persister" />
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.scanners.cql" value="&quot;coalesceentity.name&quot; = 'unit_test'" />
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
| com.incadencecorp.scanners.cql | String | null |  CQL String for filtering the results. |
| com.incadencecorp.scanners.lastscan | DateTime | null |  Last time the scan successfully completed. |
| com.incadencecorp.scanners.window | Integer | 0 | Number of X since the last scan to confine the scanner to a duration. 0 = use after filter instead of duration. |
| com.incadencecorp.scanners.window.units | TimeUnit | DAYS | Units of the specified window parameter |
| com.incadencecorp.scanners.max| Integer | 200 | Max results / scan. Last scan date will be based off the results. |

You will need to add Coalesce.Helper.Time.Formats to coalesce.properties: 

| DB | Format | 
| --- | --- | 
| Derby | yyyy-MM-dd HH:mm:ss.S | 
| Accumlo | EEE MMM dd HH:mm:ss 'GMT' yyyy |   

    Coalesce.Helper.Time.Formats=yyyy-MM-dd HH:mm:ss.S,EEE MMM dd HH:mm:ss 'GMT' yyyy

##### Example

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.AfterLastModifiedScanImpl2" init-method="setup">
        <property name="name" value="Last Modified Scan" />
        <property name="source" ref="persister" />
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.scanners.cql" value="&quot;coalesceentity.name&quot; = 'unit_test'" />
                <entry key="com.incadencecorp.scanners.lastscan" value="2017-11-01T20:20:32.111+00:00" />
                <entry key="com.incadencecorp.scanners.days" value="1" />
                <entry key="com.incadencecorp.scanners.max" value="50" />
            </map>
        </property>
    </bean>

## File Scanner

This implementation checks a directory for files that have been created where the filename is the entity's key. You can pair this with the FileHandlerImpl.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.directory | String | null | Specifies a directory the scanner can use. This can either be absolute "file:/..." or relative from System.getProperty("user.dir"). |
| com.incadencecorp.scanners.max| Integer | 200 | Max results / scan. Last scan date will be based off the results. |


##### Example

    <bean class="com.incadencecorp.coalesce.synchronizer.service.scanners.FileScanImpl" init-method="setup">
        <property name="name" value="File Scan" />
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.directory" value="sync" />
                <entry key="com.incadencecorp.scanners.max" value="50" />
            </map>
        </property>
    </bean>

