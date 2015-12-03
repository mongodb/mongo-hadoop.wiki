This page covers how to configure the MongoDB Hadoop Connector to connect to MongoDB over SSL.

### Turning SSL On

To turn on SSL, just set the `ssl` option in the [connection string](https://docs.mongodb.org/manual/reference/connection-string/#uri.ssl). This will be set in [`mongo.input.uri`](https://github.com/mongodb/mongo-hadoop/wiki/Configuration-Reference#mongoinputuri)/[`mongo.auth.uri`](https://github.com/mongodb/mongo-hadoop/wiki/Configuration-Reference#mongoauthuri) like this:

    mongodb://hostname:port/database.collection?ssl=true

### Validating Certificates

To validate the server's certificate, you may need to configure a few JVM system properties. Instructions for how to con figure the JVM can be found in the [MongoDB Java Driver Reference](http://mongodb.github.io/mongo-java-driver/3.0/driver/reference/connecting/ssl/). These options should be passed in the `HADOOP_OPTS` environment variable on each node where the connector is running. Additionally, each node in the cluster will need to have a trust store, as mentioned in the driver reference:

    $ export HADOOP_OPTS='-Djavax.net.ssl.trustStore=/path/to/trust/store -Djavax.net.ssl.trustStorePassword=password'
    $ # start/restart Hadoop service
