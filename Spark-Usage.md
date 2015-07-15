This page describes how to use the MongoDB Hadoop Connector with Spark.

### Installation

1. Obtain the MongoDB Hadoop Connector. You can either [build it](https://github.com/mongodb/mongo-hadoop#building) or [download the jars](https://github.com/mongodb/mongo-hadoop/releases). The [releases](https://github.com/mongodb/mongo-hadoop/releases) page also includes instructions for use with [Maven](https://maven.apache.org/) and [Gradle](http://gradle.org/). For Spark, all you need is the "core" jar.
2. Get a JAR for the [MongoDB Java Driver](http://docs.mongodb.org/ecosystem/drivers/java/).

These are the only two depencies for building a project using Spark and MongoDB.

### Basic Usage

This goes through the basics of setting up your Spark project to use MongoDB as a source or a sink. Although the example code is in Java, the equivalent code should work in Scala as well. PySpark is not supported. At a high level, here's what we're going to do:

1. Create a new `Configuration` so we can set options on the MongoDB Hadoop Connector.
2. Create a new `RDD` by calling the `newAPIHadoopRDD` method on a `SparkContext` object, passing in the `Configuration` and the `InputFormat` class we want to use, based on whether we want to read from a live cluster or a BSON snapshot.
3. When we're ready to save data back into MongoDB or a BSON file, we'll call the `saveAsNewAPIHadoopFile` method on the RDD with the `OutputFormat` class we want.

Here's a basic runthrough:

```java

// Set configuration options for the MongoDB Hadoop Connector.
Configuration mongodbConfig = new Configuration();
// MongoInputFormat allows us to read from a live MongoDB instance.
// We could also use BSONFileInputFormat to read BSON snapshots.
mongodbConfig.set("mongo.job.input.format",
                  "com.mongodb.hadoop.MongoInputFormat");
// MongoDB connection string naming a collection to use.
// If using BSON, use "mapred.input.dir" to configure the directory
// where BSON files are located instead.
mongodbConfig.set("mongo.input.uri",
                  "mongodb://localhost:27017/db.collection");

// Create an RDD backed by the MongoDB collection.
JavaPairRDD<Object, BSONObject> documents = sc.newAPIHadoopRDD(
    mongodbConfig,            // Configuration
    MongoInputFormat.class,   // InputFormat: read from a live cluster.
    Object.class,             // Key class
    BSONObject.class          // Value class
);

// Create a separate Configuration for saving data back to MongoDB.
Configuration outputConfig = new Configuration();
outputConfig.set("mongo.output.format",
                 "com.mongodb.hadoop.MongoOutputFormat");
outputConfig.set("mongo.output.uri",
                 "mongodb://localhost:27017/output.collection");

// Save this RDD as a Hadoop "file".
// The path argument is unused; all documents will go to 'mongo.output.uri'.
documents.saveAsNewAPIHadoopFile(
    "file:///this-is-completely-unused",
    Object.class,
    BSONObject.class,
    MongoOutputFormat.class,
    outputConfig
);

// We can also save this back to a BSON file.
Configuration bsonOutputConfig = new Configuration();
bsonOutputConfig.set(
    "mongo.job.output.format",
    "com.mongodb.hadoop.BSONFileOutputFormat"
);
documents.saveAsNewAPIHadoopFile(
    "hdfs://localhost:8020/user/spark/bson-demo",
    Object.class,
    BSONObject.class,
    BSONFileOutputFormat.class,
    bsonOutputConfig
);
```
