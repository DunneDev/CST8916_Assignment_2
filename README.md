# CST8916 Assignment 2

## Executive Summary

In this comparison I will analyze AWS, Azure, and Google Cloud and compare
capabilities to support remote data and real-time applications. We compare
their offerings across API management, GraphQL, WebSocket, data streaming, and
stream analytics services.

### REST API

AWS API Gateway is flexible and feature-rich, Azure API Management
offers strong enterprise features, and Google Cloud
provides a lightweight but efficient API Gateway plus more full-featured Apigee
for enterprise governance.

### GraphQL

AWS has a native GraphQL service with real-time subscription support, Azure
supports GraphQL through its API Management in both pass-through and synthetic
modes, while Google Cloud can support GraphQL via third-party or custom
implementations.

### WebSockets

AWS supports WebSockets through API Gateway. Azure supports real‑time via
various messaging services and its API Management. Google Cloud requires more
custom work for WebSockets, often using Compute or App Engine or other
services.

### Data Streaming

For ingestion and streaming Amazon offers AWS Kinesis. Azure offers Event Hubs
and Event Grid, Google Cloud uses Pub/Sub and Dataflow. For stream analytics, AWS
has Kinesis Analytics, Azure has Azure Stream Analytics, and Google Cloud
offers Dataflow and Apache Beam for unified stream and batch processing.

### Recommendations

For real-time applications with heavy GraphQL subscription or WebSocket needs,
AWS via AppSync is likely the strongest.

For enterprise API management, especially where governance, developer portal,
and hybrid or multi-cloud deployment are needed, Azure API Management or Google
Cloud Apigee are good choices.

For large-scale data streaming and analytics where stream processing is needed,
use Google Cloud with Pub/Sub and Dataflow or AWS with Kinesis. Azure is
competitive when using Event Hubs and Stream Analytics, especially in
Microsoft-centric environments.

## Introduction

The purpose of this report is to compare how AWS, Azure, and Google Cloud
support remote data and real-time applications, particularly through services
that support REST, GraphQL, WebSockets, data streaming, and real-time
analytics. We will determine most suitable cloud provider for applications that
require both API management and real-time data processing.

AWS is the longest-standing major cloud provider, known for its vast number of
services, strong serverless ecosystem, and mature data streaming products.

Azure is easily integrated with enterprise tools (especially Microsoft tools)
and offers powerful API management, real-time services, and analytics.

Google Cloud is strong in data engineering and analytics, API Gateway, and
enterprise-grade API management via Apigee.

## Service Comparison

### RESTful API Services

#### Google Cloud REST API Services

Google Cloud offers 3 main ways of managing APIs endpoints: Apigee, API
Gateway, and Cloud Endpoints.

##### Apigee

Apigee is Google's fully featured API management platform. It can be used in
any environment (on-premises, cloud, or hybrid). It provides a convenient
portal for management. It has two pricing models: pay-as-you-go and
subscription tiers.

##### API Gateway

API Gateway is fully managed API service designed for serverless workloads.
Includes authentication, key validation and monitoring features. Has a single
pricing model which is consumption based.

##### Cloud Endpoints

Cloud Endpoints is a configurable gateway. Developers will have to manage the
API but provides flexibility in deploying on own private networks while still
having features of API Gateway such as authentication.

#### Azure REST API Services

Azure offers it's API features through Azure API management. API management
provides two different types of gateways: managed and self-hosted.

##### Managed Gateway

The fully managed API gateway routes traffic to the appropriate services. It
has security features such as authentication and logging. It can be configured
to cache responses to speed up response time and reduce load.

##### Self-hosted Gateway

The self-hosted gateway is a docker container that can be hosted anywhere.
While not having the built-in cache and private endpoints it allows the
flexibility to use it with hybrid and multicloud environments.

#### AWS REST API Services

AWS offers Amazon API Gateway for HTTP, REST, and WebSockets. In the context of
comparing services for REST APIs I will compare the REST and HTTP gateways
since WebSocket has different use cases outside REST.

##### REST API Gateway

REST API Gateways provide complete API management tools such as providing API
keys for clients and per-client rate limiting and throttling. It also provides
more security features than HTTP API Gateway with resource policies.

##### HTTP API Gateway

The HTTP API Gateway offers fewer features when compared to the REST gateway.
It can't have private endpoints, can't use the AWS Web Application Firewall.
There are also fewer development features such as custom gateway responses and
caching. While it is no as feature complete as the REST API Gateway, it is not
as expensive. If you didn't need the features that REST API Gateway provides
then you are just better off choosing HTTP API Gateway.

#### REST API Services Comparison of Features

### GraphQL Services

#### Google Cloud GraphQL Services

Google supports GraphQL through Apigee. Apigee allows you to implement GraphQL
policies to manage requests, validate schemas, and enforce limits.

#### Azure GraphQL Services

Azure offers its GraphQL API services through API management. They provide two
models: pass-through GraphQL and synthetic GraphQL.

##### Passthrough GraphQL API

With passthrough GraphQL API you can connect Azure API Management with an
existing GraphQL service endpoint. This lets you leverage the features of Azure
API Management without modifying the existing service.

##### Synthetic GraphQL API

Synthetic GraphQL combines multiple API endpoints allowing you to create a
custom schema. It can access various Azure services such as Azure SQL and
Cosmos DB.

#### AWS GraphQL Services

AWS offers a dedicated GraphQL service called AWS AppSync. It integrates
directly into the AWS ecosystem. It can use AWS data sources such as DynamoDB
and Lambda.

### WebSocket Services

#### Google Cloud WebSockets

Google Cloud supports WebSockets through Cloud Run. While Google Cloud doesn't
offer a fully managed WebSocket API, Cloud Run allows WebSocket servers to run
with minimal configuration.

#### Azure WebSockets

Azure provides native WebSocket support through Application Gateway. Endpoints
Use HTTP before upgrading to WebSockets.

### Data Streaming Services

#### AWS Data Streaming

AWS has Kinesis Data Streams which is a managed high-throughput ingestion
stream service. It has on demand pricing or provisioned shards.

#### Azure Data Streaming

IoT hub ingests IoT data streams with bidirectional communication. It has
built-in features for device authentication.

#### Google Cloud Data Streaming

Google Cloud has Pub/Sub for global real-time messaging. It can integrate
with data streaming/processing tools like Dataflow.

### Stream Analytics

#### AWS Stream Analytics

Kinesis Data Analytics allows SQL based real-time analytics over data in
Kinesis streams. Pricing is based on Kinesis Processing Units per hour. It
integrates with other services such as Lambda and Firehose.

#### Azure Stream Analytics

Azure Stream Analytics is a real-time analytics engine. You can define
streaming queries in SQL-like language, integrate with input sources like Event
Hubs, IoT Hub, Blob Storage, and output to Power BI, and SQL databases

#### Google Cloud Stream Analytics

Dataflow is based on Apache Beam and supports both batch and streaming in a
unified model. Supports windowing, triggers, exactly-once semantics, and
serverless architecture. Combine Dataflow with Pub/Sub for real-time ingestion
and analytics.

## Use Case Analysis

### Use Case 1: Real-Time Chat Application

We are building a multi-platform chat app where users should receive real-time
updates when a new message is posted in a chat room. It will use GraphQL API
for queries to fetch chat history, mutations to send message, and subscriptions
to receive new messages. It will use WebSockets for real time stateful
connections to support the network stack for the chat application. It will need
to scale many concurrent clients.

#### Recommendation: AWS

Use AWS AppSync which supports GraphQL mutations, queries, and real-time
subscriptions out-of-the-box. Real-time updates will be WebSocket‑based, and
AppSync handles connection management. The pricing model aligns well pay per
millions of operations For backend storage, you could use DynamoDB or another
data source that AppSync supports, giving a serverless, scalable architecture.

The justification is there will be minimal custom work for subscription and
real-time logic since AppSync handles it natively. It also has a transparent
cost model. It will give us the high scalability for many concurrent
connections that we need

### Use Case 2: Real-Time Analytics for IoT Sensors

You have thousands of IoT devices sending telemetry data such as temperature
and humidity every few seconds. You want to ingest this data, run real-time
analytics for anomalies, and store processed data for longer-term analysis. It
needs high throughput ingestion from many IoT devices. Real-time stream
processing will be used to filter, aggregate the data streams for long-term
storage of processed data.

#### Recommendation: Google Cloud

Use Pub/Sub for ingestion with its serverless, scalable, and globally available
messaging. Use Dataflow for streaming analytics. We can use windowing, triggers
with autoscaling. We will output results to BigQuery and to other sinks such as
BigTable.

The justification is that Google Cloud’s unified batch and stream model via
Dataflow makes development simpler. Pub/Sub handles large ingestion scale
without provisioning. Costs are predictable in terms of resource usage, and
autoscaling helps optimize for variable workloads.

## Conclusion

AWS is particularly strong for applications that need native GraphQL with
real-time subscriptions and managed WebSocket communication with AppSync and API
Gateway.

Azure is useful when an enterprise cares about API management,
governance, and hybrid deployment, especially with its API Management product.

Google Cloud stands out for data streaming and analytics use cases, thanks to Pub/Sub
and Dataflow’s serverless, unified model.

### Overall Recommendation

For real-time interactive apps use AWS AppSync. For enterprise grade API
management consider Azure API Management or Apigee on Google Cloud if you need
multi-cloud integration.

For high scale data ingestion analytics Google Cloud is what I would recommend.

## References

[Compare AWS and Azure services to Google Cloud](https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)

[Addressing your API use cases: Choosing between Apigee, API Gateway, and Cloud Endpoints](https://cloud.google.com/blog/products/application-modernization/choosing-between-apigee-api-gateway-and-cloud-endpoints)

[API gateway in Azure API Management](https://docs.azure.cn/en-us/api-management/api-management-gateways-overview)

[What is Amazon API Gateway?](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)

[Choose between REST APIs and HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)

[Overview of GraphQL APIs in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/graphql-apis-overview)
[Using GraphQL](https://docs.cloud.google.com/apigee/docs/api-platform/develop/graphql)

[What is AWS AppSync?](https://docs.aws.amazon.com/appsync/latest/devguide/what-is-appsync.html)

[Using WebSockets](https://docs.cloud.google.com/run/docs/triggering/websockets)

[What is Amazon Kinesis Data Streams?](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)

[Choose a stream processing technology in Azure](https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/stream-processing)

[Choose Pub/Sub or Pub/Sub Lite](https://docs.cloud.google.com/pubsub/docs/choosing-pubsub-or-lite)

[What Is Amazon Kinesis Data Analytics for SQL Applications?](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/what-is.html)
[Dataflow overview](https://docs.cloud.google.com/dataflow/docs/overview)

[Welcome to Azure Stream Analytics](https://learn.microsoft.com/en-us/azure/stream-analytics/stream-analytics-introduction)
