In the current implementation, SDB is a proxy running at the client side, which is responsible for 
* encrypting sensitive data;
* uploading data to the service provider;
* rewriting the original queries by substituting those operations involving sensitive columns for a set of UDFs provided by SDB;
* sending the rewritten query to the service provider;
* retrieving the encrypted query result;
* decrypting the encrypted result and returning it to users.     

## Prequisite

The current version of SDB only support Hive on Spark. Therefore, users need to configure Hive, HDFS and Spark at the server side.  To configure Hive on Spark, one can follow this [link](https://cwiki.apache.org/confluence/display/Hive/Hive+on+Spark%3A+Getting+Started).

SDB requires:
* JDK 1.8
* Hive 1.2.1 (other versions are not tested)
* Spark 1.4.1 (other versions are not tested)
* Hadoop 2.4 (other version are not tested)
* Maven 3

To build SDB from source, execute the following command,
    
    mvn package -DskipTests

Some tests may fail, so just skipping them is fine.

## Configuration
You can configure the properties of the SDB proxy by

    conf/sdb-connection.xml

You can configure the metastore for SDB by

    conf/sdb-metastore.xml

Currently, it can only use Embedded Derby as the metastore.

All server related properties are specified by

    conf/sdb-server.xml

For example, you need to specify the jdbc url of the server like this

    <property>
        <name>edu.hku.sdb.conf.jdbc.url</name>
        <value>jdbc:hive2://andy-server:10000</value>
    </property>

Also the username, password, and database name

    <property>
        <name>edu.hku.sdb.conf.database.username</name>
        <value>andy</value>
    </property>

    <property>
        <name>edu.hku.sdb.conf.database.password</name>
        <value></value>
    </property>

    <property>
        <name>edu.hku.sdb.conf.database.name</name>
        <value>default</value>
    </property>

Besides, after you have built the project, you need to copy the sdb-udfs-hive*jar to the home directory of the server. The reason are that, (i) SDB needs to add it to the hiveserver2 when it starts, and (ii) hiveserver2 needs the jar is either in the same machine with it or in HDFS. In the future, we will make it more handy.   

## Run SDB
After finish all the setup above, you can now run the SDB proxy. Just run the following command in the root directory of SDB.

    /bin/start-proxy.sh

Then, it will start the proxy and listen on connections.

## Connecting to SDB in your program
SDB provide a set of JDBC-like api to let other programs connect to it. Just import the sdb-connector-*.jar into you java program.

We also provide a simple web client that let you try the SDB system. To start the web client, simply run the following command at the webclient directory  

    ./activator run

Now, you should be able to assess the web client at localhost:9000 .