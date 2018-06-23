# What is Easy Jobs?

Easy Jobs is a simple job server for Java. It allows you to define jobs and request their executions through a restful API.

# How does it work?

Easy Jobs stores meta-data of jobs in a relational database. Three tables are used: `job`, `job_request` and `job_execution`.
The job server polls the `job_request` table regularly looking for pending job requests.
When a job request comes in, the job server creates a job instance of the requested job and executes it:

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/j-easy/easy-jobs/images/easy-jobs.png" width="80%">
</p>

The job server uses a pool of worker threads to execute jobs.
Job requests are submitted through a restful API.