## Installation

* Ingest: 52.222.19.251
* Postgres: 52.222.74.184

1. Build (Skip this if a tarball is provided)

<pre>
    cd ${coalesce repo}/src/Coalesce.Bom
    mvn clean install -DskipTests -P bundles
</pre>

2. Copy Tarball

<pre>
    scp -i ~/BDP_key.pem ${coalesce repo}/src/Coalesce.Dist/coalesce-karaf-dist/target/coalesce-karaf-dist-0.0.25-SNAPSHOT.tar.gz root@${Server}:~/karaf
</pre>

3. Extract 

<pre>
    ssh -i ~/BDP_key.pem root@${Server}
    mkdir coalesce
    tar -xf coalesce-karaf-dist-0.0.25-SNAPSHOT.tar.gz -C coalesce/.
</pre>

4. Run

<pre>
    ./coalesce/bin/start clean
</pre>

5. Connect

<pre>
    ./coalesce/bin/client
</pre>

## Configuration

### Installing as a Service

Coming Soon

### Switching Persisters
1. Within <karaf>/etc/org.apache.karaf.features.cfg replace persister-derby-feature with the feature containing the desired persister or add additional features if multiple persister types are desired.
1. Replace the persister bean impl. 
1. Restart Karaf

The feature name and example bean XML can be obtained from [[ Persisters ]].

#### Example (Switching to Accumulo)

1. Open <karaf>/etc/org.apache.karaf.features.cfg
1. Replace persister-derby-feature with persister-accumulo-feature
1. Save and restart Karaf if it was running (Blueprints should now fail because Derby is missing)
1. Replace persister bean in service-blueprint.xml and rest-blueprint.xml with (replacing ${password} with the actual password and modifying the settings as needed):
##### Original
    <bean id="persister"
        class="com.incadencecorp.coalesce.framework.persistance.derby.DerbyPersistor">
    </bean>
##### Replacement
    <bean id="persister"
        class="com.incadencecorp.coalesce.framework.persistance.accumulo.AccumuloPersistor">
        <property name="connectionSettings">
            <bean class="com.incadencecorp.coalesce.framework.persistance.ServerConn">
                <property name="database" value="accumulodev" />
                <property name="serverName" value="accumulodev" />
                <property name="user" value="root" />
                <property name="password" value="${Password}" />
            </bean>
        </property>
    </bean>

