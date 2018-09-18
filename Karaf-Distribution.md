## Installation

1. If you have not already done so, clone the GitHub Coalesce repository.

2. Install node.js and NPM 

   https://nodejs.org/en/

3. Build (Skip this if a tarball or Docker image is provided)

<pre>
    cd {coalesce repo}/src/Coalesce.Bom
    mvn clean install -DskipTests -P bundles,react,dist
</pre>

If this is the first time compiling, it may fail on the dist profile.  Cd to coalesce/src/Coalesce.Dist and compile in that directory.  Subsequent compiles will be fine.

### Run Local Instance

4. Copy Tarball

<pre>
    scp -i ~/BDP_key.pem ../Coalesce.Dist/coalesce-karaf-dist/target/coalesce-karaf-dist-*.tar.gz root@{Server}:~/.
</pre>

5. Extract 

<pre>
    ssh -i ~/BDP_key.pem root@{Server}
    mkdir coalesce
    tar -xf coalesce-karaf-dist-0.0.27-SNAPSHOT.tar.gz -C coalesce/.
</pre>

6. Run

<pre>
    ./coalesce/bin/start clean
</pre>

7. Connect

<pre>
    ./coalesce/bin/client
</pre>

Or

<pre>
    ssh -p 8101 karaf@localhost
    password: karaf
</pre>

### Run Docker Instance

4. Run Image

<pre>
    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 192.168.11.3:8082/coalesce-karaf:0.0.29-SNAPSHOT
</pre>

5. Connect

<pre>
    ssh -p 8101 karaf@localhost
    password: karaf
</pre>

Refer to [Docker](https://github.com/InCadence/coalesce/wiki/Docker-Image) for more details about running as Docker.

## Configuration

### Installing as a Service

Coming Soon

### Switching Persisters
1. Open {karaf}/etc/org.apache.karaf.features.cfg
1. Replace persister-derby-feature with feature containing the desired persister. You can add multiple persister features to enable access to multiple data store types.
1. Replace the persister bean impl within blueprints located in {karaf}/deploy. 
1. Restart Karaf

The feature name and example bean XML can be obtained from [[ Persisters ]].

#### Example (Switching to Accumulo)

1. Open {karaf}/etc/org.apache.karaf.features.cfg
1. Replace persister-derby-feature with persister-accumulo-feature
1. Replace persister bean in {karaf}/service-blueprint.xml and {karaf}/rest-blueprint.xml with (replacing {password} with the actual password and modifying the settings as needed):
##### Original
    <bean id="persister"
        class="com.incadencecorp.coalesce.framework.persistance.derby.DerbyPersistor">
    </bean>
##### Replacement
    <bean id="persister"
        class="com.incadencecorp.coalesce.framework.persistance.accumulo.AccumuloPersistor">
        <argument>
            <bean class="com.incadencecorp.coalesce.framework.persistance.ServerConn">
                <property name="database" value="accumulodev" />
                <property name="serverName" value="accumulodev" />
                <property name="user" value="root" />
                <property name="password" value="{Password}" />
            </bean>
        </argument>
    </bean>

## Servers

* Ingest: 52.222.19.251
* Postgres: 52.222.74.184
* Test VM: 52.61.27.89
* Test VM2: 52.222.122.50
* Geo Server: bdpgeoserver.bdpdev.incadencecorp.com