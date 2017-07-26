# Synchronizer's Handlers

## Overview

Handler implementations are used to handle operation errors. If a handler is not specified and an [Operation](Operations) errors out the [Driver](Drivers) will continue to try the operation on each trigger which can create a blocking impasse. 

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.operations.CopyOperationImpl" >

        ...

        <property name="handler">
            <bean class="...">

                ...

            </bean>
        </property>
    </bean> 

</pre-formatted>

## File Handler

This implementation creates a file with the name as the entity's key that caused the error. The content of the file is the full stack trace. If the error is successfully written to a file it will report that the error was handled and allows the operation to continue.

##### Parameters

| Parameter | type | Default | Description |
| --- | --- | --- | --- |
| com.incadencecorp.directory | String | null | Specifies a directory the scanner can use. This can either be absolute "file:/..." or relative from System.getProperty("user.dir"). |
| com.incadencecorp.subdirlen | Integer | 0 | When creating filenames from UUIDs this determines the sub-directory which is based of the first X characters of the UUID.  |

##### Example

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.handlers.FileHandlerImpl">
        <property name="parameters" > 
            <map>
                <entry key="com.incadencecorp.directory" value="/home/evans_home/n78554/fsd-workspace/karaf/instances/DSS-Synchronizer/errors" />
                <entry key="com.incadencecorp.subdirlen" value="2" />
            </map> 
        </property>
    </bean>

</pre-formatted>


## Logger Handler

This implementation will log the failure as a warning along with the stack trace if DEBUG is enabled. It report that the error was handled and allows the operation to continue.

##### Example

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.handlers.LoggerHandlerImpl"/>

</pre-formatted>

## Pass Through Handler

This implementation always returns false indicating that the operation needs to handle the error message.

##### Example

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.handlers.PassThroughHandlerImpl"/>

</pre-formatted>