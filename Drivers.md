# Synchronizer Drivers

## Overview

## Interval Driver

This implementation executes a [Scan](Scanners) on a configurable interval and performs operations in sequential order on the results of the scan.

##### Parameters

| Parameter | type | Default | Description |
| --- | --- | --- | --- |
| com.incadencecorp.scanner.driver.threads | Integer | 20 |  Max number of threads to execute operations on. |
| com.incadencecorp.scanner.driver.delay | Integer | 0 |  Delay before driver starts processing data after starting it. |
| com.incadencecorp.scanner.driver.interval | Integer | 0 | Periodic interval in which the driver should be ran. Used by the Interval driver. |
| com.incadencecorp.scanner.driver.intervalunits | TimeUnit | SECONDS |  Units of the interval. |

##### Example

<pre-formatted>

    <bean id="driver" class="com.incadencecorp.coalesce.synchronizer.service.drivers.IntervalDriverImpl" init-method="setup">
        <property name="name" value="Example Driver" />
        <property name="scan">
            <bean class="..." init-method="setup">
                ...
            </bean>
        </property>
        <property name="operations">
            <array>
                <bean class="...">
                    ...
                </bean>
                <bean class="...">
                    ...
                </bean>
            </array>
        </property>
        <property name="parameters">
            <map>
                <entry key="com.incadencecorp.driver.delay" value="10" />
                <entry key="com.incadencecorp.driver.interval" value="30" />
                <entry key="com.incadencecorp.driver.intervalunits" value="SECONDS" />
                <entry key="com.incadencecorp.driver.threads" value="30" />
            </map>
        </property>
    </bean>

</pre-formatted>

## Property Driver

This implementation extends IntervalDriverImpl and adds a criteria requiring a property to be true for it to execute.

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.scanner.driver.threads | Integer | 20 |  Max number of threads to execute operations on. |
| com.incadencecorp.scanner.driver.delay | Integer | 0 |  Delay before driver starts processing data after starting it. |
| com.incadencecorp.scanner.driver.interval | Integer | 0 | Periodic interval in which the driver should be ran. Used by the Interval driver. |
| com.incadencecorp.scanner.driver.intervalunits | TimeUnit | SECONDS |  Units of the interval. |
| com.incadencecorp.scanner.driver.execute | Boolean | false |  Indicates whether the scan should be initiated. |

##### Example

<pre-formatted>

    <bean id="driver" class="com.incadencecorp.coalesce.synchronizer.service.drivers.PropertyDriverImpl" init-method="setup">
        <property name="name" value="Example Driver" />
        <property name="scan">
            <bean class="..." init-method="setup">
                ...
            </bean>
        </property>
        <property name="operations">
            <array>
                <bean class="...">
                    ...
                </bean>
                <bean class="...">
                    ...
                </bean>
            </array>
        </property>
        <property name="propertyLoader">
            <bean class="com.incadencecorp.coalesce.synchronizer.api.common.PropertyLoader">
                <argument ref="..." />
                <argument value="config.properties" />
            </bean>
        </property>
        <property name="parameters">
            <map>
                <entry key="com.incadencecorp.driver.delay" value="10" />
                <entry key="com.incadencecorp.driver.interval" value="30" />
                <entry key="com.incadencecorp.driver.intervalunits" value="SECONDS" />
                <entry key="com.incadencecorp.driver.threads" value="30" />
                <entry key="com.incadencecorp.driver.execute" value="TRUE" />
            </map>
        </property>
    </bean>

</pre-formatted>
