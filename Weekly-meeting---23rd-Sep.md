####Time:
2pm to 3 pm, 23/09/2015
#### Address:
A346, CS building
#### Prepared questions:
1. When should we setup the test environment?
   The benchmark framework is not ready yet. We could write scripts to install softwares automatically. When it is ready to do benchmark, we could launch instances very quickly. It means that we donot need launch 10-20 small instances at this moment.  
   Setup the environment to all node if possible
2. Which real-time stream software we will benchmark and the corresponding version?
   For spark, do we benchmark Spark Standalone, Spark-Mesos or Spark-YARN?  
   Stand alone
3. Do we need optimize the real-time software configure?
   Optimize for our experiment cluster
4. How do we desigon data model and workload model for our benchmark system?
   Data generator
5. Which version of real time stream system will be benchmarked?  
   Latest release version  
#### Discusses
Dta model, generator  
Install all software in one node, run each separately
#### Following work
30-40 references, include benchmark(graph benchmark), performance analysis(blog)     
Make a plan with milestones  
Get familiar with Latex, [Bibdesk](http://bibdesk.sourceforge.net/)  
Setup experiment cluster and install softwares  
Run sample application with Kafka + Real time stream system(Spark, Storm, Flink)
### Open questions
What kind of data model would be used in the benchmark system?
![Meeting graph 1](https://github.com/wangyangjun/RealtimeStreamBenchmark/blob/master/images/img077.jpg)
![Meeting graph 2](https://github.com/wangyangjun/RealtimeStreamBenchmark/blob/master/images/img078.jpg)