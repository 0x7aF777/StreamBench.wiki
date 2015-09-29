[Apache Spark Resource Management and YARN App Models](http://blog.cloudera.com/blog/2014/05/apache-spark-resource-management-and-yarn-app-models/)  

#### Standalone cluster submit example  
/usr/local/spark/bin/spark-submit \  
    --class org.apache.spark.examples.JavaWordCount \  
    --total-executor-cores 5 \  
    --executor-memory 800m \  
    /usr/local/spark/lib/spark-examples-1.5.0-hadoop2.6.0.jar /usr/local/spark/README.md  
