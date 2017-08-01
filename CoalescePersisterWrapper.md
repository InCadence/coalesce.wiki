# CoalescePersisterWrapper 

This implementation is a wrapper for the ICoalescePersistor interface allowing filters to be specified to either exclude or include entities from being saved by the specified persister. 

## Artifact

    <artifact>
        <groupId>com.incadencecorp.coalesce</groupId>
        <artifactId>coalesce-core</artifactId>
        <version>...</version>
    </artifact>

## Blueprint Example

##### CoalescePersisterWrapper Agruments: 
1. The persister that this implementation wraps.
1. Specifies whether or not the following argument should be treated as an inclusion or exclusion list.
1. An array of objects that should either be included or excluded based on the previous argument. Wild cards can be used.

##### ObjectMetaData Arguments:
1. Filters objects based off whether their key starts with the specified value.
1. Filters objects that match the specified name.
1. Filters objects that match the specified source.
1. Filters objects that match the specified version.

This example wraps a postgres persister and will filter out any object with the name of 'Metrics'.

    <bean id="postgresfilter" class="com.incadencecorp.coalesce.framework.persistance.CoalescePersisterWrapper">
        <argument>
            <ref component-id="postgres" />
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

In your blueprint where you would have specified the posgres persister, you would instead use postgresfilter. The (*) is the same as passing in no arguments and will result in that parameter being ignored. 
