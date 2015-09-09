In the current implementation, SDB is a proxy running at the client side, which is responsible for 
* encrypting sensitive data;
* uploading data to the service provider;
* rewriting the original queries by substituting those operations involving sensitive columns for a set of UDFs provided by SDB;
* sending the rewritten query to service provider;
* retrieving the encrypted query result;
* decrypting the encrypted result and returning to users.     

## Prequisite

The current version of SDB only support Hive on Spark. Therefore, user need to configure Hive, HDFS and Spark at the server side.  

SDB requires:
* JDK 1.8
* Hive 1.2.1 (other versions are not tested)
* Spark 1.4.1 (other versions are not tested)
* Maven 3

To build SDB from source, execute the the command,
    
    mvn package -DskipTests

Some test may fail, so just skipping them is fine.

## Configuration
You can tailor the specification to meet you special need by modifying the file

    cong/bigframe-core.xml

For example, to select an application domain to benchmark on, you can specify the corresponding domain name

	<property>
		<name>bigframe.application.domain</name>
		<value>BI</value>
		<description>
			Choose the application domain you want to benchmark on.
			Currently, supported applications are: BI
		</description>
	</property>

To specify the data volume, you can enter an number presented your data size,
	
	<property>
		<name>bigframe.datavolume</name>
		<value>10</value>
		<description>
			tiny: around 10GB
			small: around 100GB
			medium: around 1TB
			large: around 10TB
			extra large: around 100TB 
		</description>
	</property>

Besides the 3V's, you can also specify which engine the query will run on. Further more, if a query involves several data types, you can even tell BigFrame which engine will do the job for each specific data type. For example,

	<property>
		<name>bigframe.queryengine.relational</name>
		<value>hadoop</value>
	</property>
	
	<property>
		<name>bigframe.queryengine.graph</name>
		<value>hive-tez</value>
	</property>
	
	<property>
		<name>bigframe.queryengine.nested</name>
		<value>spark</value>
	</property>

	<property>
		<name>bigframe.queryengine.text</name>
		<value>hive-tez</value>
	</property>

Of course, you need to install and setup the corresponding systems before actually run the queries, BigFrame will not do this job for you. 

## BigFrame Configuration

Before running BigFrame, you need to edit the `conf/config.sh` to set the following variables:

    HADOOP_HOME: By default, it tries to get it from the environment variables.
    TPCDS_LOCAL: A temp directory to store the imtermediate data for tpcds generator. 

There are other variable related to the drivers. For example, you need to tell where BigFrame can find Spark if you want to run the benchmark on Spark. This can be done by specified the SPARK_HOME parameter as follow

    SPARK_HOME=/path/to/spark_home

## Run SDB
After finish all the setup above, you can now run the SDB proxy. Just run the following command in the root directory of SDB

    /bin/start-proxy.sh

Then, it will start the proxy and listen on any connection to it.

## Connecting to SDB
SDB provide a set of JDBC-like api to let other programs connect to it. Just import the sdb-connector-*.jar into you java program.

We also provide a simple web client that let you try the SDB system. To start the web client, simply run the following command at the webclient directory  

    ./activator run

Now, you should be able to assess the web client at localhost:9000 .