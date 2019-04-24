## Delete Operation

This implementation deletes entities from the the target(s).

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.coalesce.synchronizer.service.operations.DeleteOperationImpl.markOnly | Boolean | false | If true entities will be physically deleted from the databases; otherwise they are only marked as deleted |
| com.incadencecorp.operations.window | Integer | 100 | Determines the number keys each task should process. | 
##### Example

<pre-formatted>

    <bean class="com.incadencecorp.coalesce.synchronizer.service.operations.DeleteOperationImpl" id="operation">
        <property name="name" value="Delete Operation"/>
        <property name="source" ref="elastic"/>
        <property name="target">
            <array>
                <ref component-id="elastic"/>
            </array>
        </property>
        <property name="properties">
            <map>
                <entry key="com.incadencecorp.coalesce.synchronizer.service.operations.DeleteOperationImpl.markOnly" value="true"/>
                <entry key="com.incadencecorp.operations.window" value="100"/>
            </map>
        </property>
    </bean>

</pre-formatted>