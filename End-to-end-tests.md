# End to End testing

1. N successful indexings. 
   1. Create a Rex release for N books.  
   1. run `EnqueueIndexJobs.new.call`. 
      1. _Verify N CreateIndexJob(s) items in TodoQueue._
   1. run `ProcessIndexJobs.new.call`. 
      1. _Verify N successful DoneIndexJob(s) items in DoneQueue._  
      1. _Verify that the N books are indexed in ElasticSearch._
      1. _Verify that the N books are indexed in DynamoDB._
1. N successful indexings & M index deletions.
   1. Create a Rex release for N+M books.  
   1. run `EnqueueIndexJobs.new.call`. 
      1. _Verify N+M CreateIndexJob(s) items in TodoQueue._
   1. Remove M books from N+M rex releases 
   1. run `EnqueueIndexJobs.new.call`. 
      1. _Verify N CreateIndexJob(s) items in TodoQueue._
      1. _Verify M DeleteIndexJob(s) items in TodoQueue_
   1. run `ProcessIndexJobs.new.call`. 
      1. _Verify N successful DoneIndexJob(s) items in DoneQueue._
      1. _Verify N book indexes in ElasticSearch, and M books removed from dynamoDB + ElasticSearch._