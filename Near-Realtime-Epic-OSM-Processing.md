TO-DO
=====

Framework Enhancements:
1. Implement developmentseed/planet-stream to write to a port for easy integration with Apache Spark-Streaming
 - Connect to Mongo and write objects directly? Does this scale with large editing events?
1. Connect Apache Spark with Hadoop Mongo Connector
1. Write complete changesets from planet-stream to Mongo (from Spark)

Questions:
1. Identify areas with the most changesets
1. Number of buildings edited
1. Length of roads edited
1. Number of new highways, roads, infrastructure
1. 