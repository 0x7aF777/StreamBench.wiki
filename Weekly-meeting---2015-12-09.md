####Time:
3:00pm to 4:30pm, 2015/12/09
#### Address:
A351, CS building
#### Works during last week:
1. Better tests(compare with mysql) on flink join operators(both windowed join and nowindowed join);      
1. Decided using logging statistic performance(latency and throughput);    
1. Implement statistic logging in Flink and Storm;  
1. Created jira in Flink project and corresponding solution project;           

### Discusses and decisions   
1. Skip spark offline test;          
1. Spark throughput(all elements/interval time);  
1. Through in beginning and ending of workload;     
1. Find better Zipf generator;  
            
 
#### Following work
1. Implement Spark performance logging;    
1. Implement performance logging statistic(hint:window percentage);       
1. Implement first version test with whole test flow;         
   
It seems that in most API of spark streaming it is impossible to know that which record is the last one of current mini-batch.