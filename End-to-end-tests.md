# End to End testing.  

Begin with these N & M items not in SQS, DynamoDB, and ElasticSearch.  
*  rake dynamoid:create_tables  #if u need to create tables

## Test plan. 
1. N successful indexings. 
   1. Create a Rex release for N books.  
   1. run `EnqueueIndexJobs.new.call`. 
      1. _Verify N CreateIndexJob(s) items in TodoQueue._
   1. run `WorkIndexJobs.new.call`. 
      1. _Verify N successful DoneIndexJob(s) items in DoneQueue._  
      1. _Verify that the N books are indexed in ElasticSearch._
      1. _Verify that the N books are set to indexed in DynamoDB._
   1. run `MonitorIndexJobs.new.call`. 
      1. _Verify that the N books are set to complete in DynamoDB._
1. N successful indexings & M index deletions.
   1. Create a Rex release for N+M books.  
   1. Follow & Verify same steps as above.    
   1. Remove M books from N+M rex releases 
   1. run `EnqueueIndexJobs.new.call`. 
      1. _Verify M DeleteIndexJob(s) items in TodoQueue_
   1. run `WorkIndexJobs.new.call`. 
      1. _Verify M successful DoneIndexJob(s) items in DoneQueue._  
      1. _Verify M books removed ElasticSearch_     
   1. run `MonitorIndexJobs.new.call`. 
      1. _Verify that the M books are deleted from DynamoDB._

Try a search
e.g, http://localhost:4003/api/v0/search?books=031da8d3-b525-429c-80cf-6c8ed997733a@14.4&q=quantum&index_strategy=I1&search_strategy=s1