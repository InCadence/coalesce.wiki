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
1. Add the persister feature as a boot feature within <karaf>/etc/org.apache.karaf.features.cfg
1. Replace the persister bean. 
1. Restart Karaf

The feature name and example bean XML can be obtained from [[ Persisters ]]. 

