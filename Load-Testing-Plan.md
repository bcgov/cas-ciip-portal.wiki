This document aims at describing the load testing procedure ran on June 1st

## Objectives
  - Verify that the system can handle the high load when approaching the deadline of the application submission
  - Collect performance data on queries and mutations
  - Assess which operations can be optimized 

## Tools
  - **[k6](https://k6.io/docs/)**, an open-source load-testing toolkit
    + in conjunction with [easygraphql-load-tester](https://github.com/EasyGraphQL/easygraphql-load-tester),
      <br>
      a GraphQL-specific layer on top of k6
  - **nodejs** to orchestrate k6 calls
  - an ad-hoc **helm** chart to deploy load-testing data and run a load-testing job on the OpenShift platform

## Testing plan
Queries: load test

Mutations: spike test


## Data Collected

## Data Monitored

## Analysis
TBD
