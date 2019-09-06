Most developers will use the "docker-compose.yml" file in the project root directory to build a Docker/Karaf installation of Coalesce that includes containers for linked services and persistors, such as Elasticsearch. However, it's also possible to build and run a bare-bones Coalesce container.

## Installation

1. If you have not already done so, clone the GitHub Coalesce repository.

2. Install node.js and NPM 

   https://nodejs.org/en/

3. Build (Skip this if a tarball or Docker image is provided)

<pre>
    mvn clean install -DskipTests -P bundles,react,dist
</pre>

If this is the first time compiling, it may fail on the dist profile.  Cd to coalesce/src/Coalesce.Dist and compile in that directory.  Subsequent compiles will be fine.

### Run a Local Instance

4. Copy Tarball

<pre>
 http://incadencenexus.incadencecorp.com:8081/nexus/service/local/repositories/releases/content/com/incadencecorp/coalesce/dist/coalesce-karaf-dist/${VERSION}/coalesce-karaf-dist-${VERSION}.zip
</pre>

[Download 0.0.32]( http://incadencenexus.incadencecorp.com:8081/nexus/service/local/repositories/releases/content/com/incadencecorp/coalesce/dist/coalesce-karaf-dist/0.0.32/coalesce-karaf-dist-0.0.32.zip)

[Download 0.0.33]( http://incadencenexus.incadencecorp.com:8081/nexus/service/local/repositories/releases/content/com/incadencecorp/coalesce/dist/coalesce-karaf-dist/0.0.33/coalesce-karaf-dist-0.0.33.zip)

5. Extract 

<pre>
    unzip -q coalesce-karaf-dist-${VERSION}.zip -d coalesce
</pre>

or if you have tarball instead:

<pre>
    tar -xf coalesce-karaf-dist-${VERSION}.tar.gz -C coalesce/.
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

### Run a Docker Instance

4. Run Image

<pre>
    docker run --name coalesce -p 127.0.0.1:8181:8181 -p 127.0.0.1:8101:8101 incadencecorp/coalesce-karaf:${VERSION}
</pre>

5. Connect

<pre>
    ssh -p 8101 karaf@localhost
    password: karaf
</pre>

Refer to [Docker](https://github.com/InCadence/coalesce/wiki/Docker-Image) for more details about running as Docker.

### Troubleshooting Karaf

If you weren't able to connect after starting the application, a handful of brief [troubleshooting steps](https://github.com/InCadence/coalesce/wiki/Troubleshooting-Karaf) should resolve the problem.

## Configuration

### Changing Default Ports

    org.ops4j.pax.web.cfg:org.osgi.service.http.port = 8181
    org.apache.karaf.shell.cfg:sshPort = 8101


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