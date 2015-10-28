####Time:
3pm to 3:50pm, 28/10/2015
#### Address:
A348, CS building
#### Works during last week:
1. Design workload operator API and implemented for Spark and Flink  
1. Implement WordCount workload base on workload operator API    
1. Survey Spark task parallel setting -- setting numPartations     
1. Survey Apache Commons Math DataGenerator   

### Discusses and decisions
1. Only reduce/flatMap operators support for Flink Grouped Streaming  
Do Flatmap operator(map to it self) on grouped streaming first     
1. Normal-Zipf distributions test data generation      
1. Skip Samza in the first version Benchmark      
1. Flink stream mapPartation operator support  
 
#### Following work
1. Finish the implementation of Workload operator API for frameworks: Spark, Storm and Flink    
1. Find out Flink stream mapPartation issue or replace method         
1. Implement first version test data generator  
1. Survey Flink Storm Compatibility  
 