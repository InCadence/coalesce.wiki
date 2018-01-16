This implementation uses a file system for storing entities and templates.

## Artifact
    <artifact>
        <groupId>com.incadencecorp.coalesce</groupId>
        <artifactId>coalesce-core</artifactId>
        <version>...</version>
    </artifact>

## Blueprint Example
### Feature
    coalesce-core-feature

### Bean
    <bean id="persister"
        class="com.incadencecorp.coalesce.framework.persistance.FilePersistorImpl">
        <property name="properties">
	    <map>
	        <entry key="com.incadencecorp.directory" value="file:///./db/" />
	        <entry key="com.incadencecorp.subdirlen" value="2" />
	    </map> 
        </property>
    </bean>

##### Parameters

| Parameter | type | Default | Description | 
| --- | --- | --- | --- |
| com.incadencecorp.directory| URI | db |  Path to use as the database. It can be relative or absolute |
| com.incadencecorp.subdirlen| Integer | 0 |  When creating filenames from UUIDs this determines the sub-directory which is based of the first X characters of the UUID.  |