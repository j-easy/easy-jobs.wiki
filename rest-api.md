The job server exposes the following REST endpoints:

|Endpoint|HTTP Method|Description|
|--------|-----------|-----------|
|/jobs|GET|Get all registered jobs|
|/requests|GET|Get all job requests|
|/requests|POST|Post a new job request|
|/executions|GET|Get all job executions|

Posting a new job request requires to specify at least the `JobId` parameter. Job parameters should be posted as JSON payload. Here is an example:

```json
$>curl \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{"jobId":"1", "name":"world"}' \
  localhost:8080/requests
```

This will request an execution of the job having `jobId=1` with parameter `name=world`. If there is no job with the given id, the request will be ignored.