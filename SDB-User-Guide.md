In the current implementation, SDB is a proxy running at the client side, which is responsible for 
* encrypting sensitive data;
* uploading data to the service provider;
* rewriting the original queries by substituting a set of UDFs provided by SDB for those operations involving sensitive columns;
* sending the rewritten query to the service provider;
* retrieving the encrypted query result;
* decrypting the encrypted result and returning it to users.     

## Prequisite

The current version of SDB can support Hive, SparkSQL and Ali ODPS. 
We have tested SDB on the following systems:
* Hive 1.2.1 (other versions are not tested)
* Spark 1.4.1 (other versions are not tested)
* Hadoop 2.4/2.6 (other versions are not tested)
* Ali ODPS

SDB requires:
* JDK 1.8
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

Since SDB is designed as a generic proxy, you can choose many supported servers you want. For example, you can connect to a Hive server by specifying the following property.  

    <property>
        <name>sdb.server.type</name>
        <value>hive</value>
        <description>
            The type of underlying database. The currently supported db are hive, odps.
        </description>
    </property>

Since SparkSQL uses the same JDBC server as Hive, just specify hive when you are going to connect to a SparkSQL server.

Then, you need to specify the jdbc url of the server like this

    <property>
        <name>sdb.server.jdbc.url</name>
        <value>jdbc:hive2://andy-server:10000</value>
    </property>

Also the username, password, and database name

    <property>
        <name>sdb.server.jdbc.username</name>
        <value>username</value>
    </property>

    <property>
        <name>sdb.server.jdbc.password</name>
        <value>pass</value>
    </property>

    <property>
        <name>sdb.server.jdbc.database</name>
        <value>default</value>
    </property>

Besides, for the case of hive, you also need to specify "HDFS_URL" and "HDFS_USER_DIR" that you will use in the file "conf/sdb-env.sh". 

After you have built the project, you need to copy the sdb-udfs-hive*jar to the home directory of the server. Then, set the variable "SDB_SERVER_UDF_PATH" in "conf/sdb-env.sh" to this path. The reasons are: (i) SDB needs to add it to the hiveserver2 when it starts, and (ii) hiveserver2 needs the jar to be either in the same machine with it or in HDFS. In the future, we will make it more handy.   

## Run SDB
After finish all the setup above, you can now run the SDB proxy. Just run the following command in the root directory of SDB.

    /bin/start-proxy.sh

Then, it will start the proxy and listen on connections.

## Connecting to SDB in your program
SDB provide a set of JDBC-like api to let other programs connect to it. Just import the sdb-connector-*.jar into you java program.

We also provide a simple web client that let you try the SDB system. To start the web client, simply run the following command at the webclient directory  

    ./activator run

Now, you should be able to assess the web client at localhost:9000 .