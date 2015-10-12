Welcome to the RealtimeStreamBenchmark wiki!

### Workloads
Word Count, Join, Top-n Words, Group, Filter, FlatMap, Window  
aggregation: Max, Min, Avg, Sum, Median   

#### Spark
map, flatMap, filter, repartition, union, reduce, countByValue,  
reduceByKey, join, cogroup, transform, updateStateByKey, window  

#### Flink
map, flatMap, filter, reduce, fold, union, groupBy, window

#### Storm
https://github.com/longdafeng/storm-examples   
sequence-split-merge  
1.1 how to do rpc  
1.2 split one stream  
1.3 merge two stream

#### Samza
Scenarios For Benchmarking Samza  
The following tests were run on the Samza 0.9 release. The benchmark Samza jobs cover four typical Samza scenarios:  

Message Passing: A Samza job which consumes messages from a source topic and those messages are immediately written to a destination topic.  
Key Counting with In-Memory State Store: A Samza job which processes incoming messages and stores the results in the built in In-memory store.  
Key Counting with RocksDB State Store: A Samza job which processes incoming messages and stores the results in a RocksDB (local disk based) store.  
Key Counting with RocksDB State Store and Persistent Changelog: A Samza job which processes incoming messages and stores the results in a RocksDB store which is backed up with a Kafka based Changelog Topic.  

#### datasets
http://cnets.indiana.edu/groups/nan/webtraffic/click-dataset/  

Wikipedia clickstream data, uncompress around 2.5GB
http://datahub.io/dataset/wikipedia-clickstream  