This page describes how to use the MongoDB Hadoop Connector with vanilla MapReduce.

### Installation

1. Obtain the MongoDB Hadoop Connector. You can either [build it](https://github.com/mongodb/mongo-hadoop#building) or [download the jars](https://github.com/mongodb/mongo-hadoop/releases). The [releases](https://github.com/mongodb/mongo-hadoop/releases) page also includes instructions for use with [Maven](https://maven.apache.org/) and [Gradle](http://gradle.org/). For MapReduce, all you need is the "core" jar.
2. Get a JAR for the [MongoDB Java Driver](http://docs.mongodb.org/ecosystem/drivers/java/).
3. Each node in the cluster will need to have access to the MongoDB Hadoop Connector JARs as well as the JAR for the [MongoDB Java Driver](http://docs.mongodb.org/ecosystem/drivers/java/). You can provision each machine in the cluster with the necessary JARs in `$HADOOP_HOME/share/hadoop/common`, for example, or you may use the Hadoop [`DistributedCache`](http://hadoop.apache.org/docs/stable/api/org/apache/hadoop/filecache/DistributedCache.html) to distribute the JARs to pre-existing nodes. This is easily done using the `-libjars` option in the `hadoop jar` command:

        hadoop jar -libjars localJarsDir/mongo-hadoop.jar,localJarsDir/mongo-java-driver.jar \
          MyJob.jar com.mycompany.HadoopJob


See the instructions on the [releases](https://github.com/mongodb/mongo-hadoop/releases) page for how to include the Mongo Hadoop Connector jars easily in your MapReduce project code.

### Writing MapReduce Jobs

There are a number of [examples](https://github.com/mongodb/mongo-hadoop/wiki#examples) for writing MapReduce jobs using the MongoDB Hadoop Connector.
