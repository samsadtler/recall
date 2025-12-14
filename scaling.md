---
recall: header
---

# Scaling Server Considerations


Queries Per Second (QPS) is the maximum number of requests a server can handle before a new machine needs to be spun up. 
Horizontal scaling is when a new machine is spun up to handle more QPS. Can be handled with K8 and docker or Nextjs. Load balancer. Increased machine size increases Queries Per Second. 

# Load Balancer

Distributes incoming requests from Appllications (APIs), Networks (browser), Gateways (firewalls), across servers, this is usually duplicated across distributed systems. [load balancing](https://samwho.dev/load-balancing)

# Load Balancer - Round Robin

Availalbe servers a looped over as new request come in. This doesn't account for request length. [load balancing](https://samwho.dev/load-balancing)


# Load Balancer - Dynamic Weighted Round Robin
 The load balancer monitors latencty of a server over time to approximate server performance. The lower the latencey the more requests a server is given by the load balancer at a time.

# Load Balancer - Request Queues

Adds a que to each server so that request can be processed in the order for which they are recieved and if one request is taking a long time and the load balancer comes back around the server doesn't have to drop the request. [load balancing](https://samwho.dev/load-balancing)



# Load Balancer - Least Requests

The load balancer keeps track of which servers have the least outstanding requests and distributes the requests there. This is the best default choice for any load balancer! It breaks when all queues are full.

# Load Balancer - Peak Exponentially Weighted Moving Average(PEWMA)

Weighted running total of latency on the server. Over time it prefers servers with the lowest latency and may avoid servers with the highest latency. Consistantly out preforms other options like Least Requests in response time P50, P95, P99 but has more complexity. This can result in more dropped requests compaired to a Least Requests load balancer. 

# Sharding 

Two types of sharding horizontal and vertical. Horizontal is when you have a lot of small tables which need to be spread across DB servers. Verticle is when a large table needs to be broken up across DB servers. 

# Kafka

Kafka is a distributed event streaming platform used for high-performance data pipelines, streaming analytics, data integration, and mission-critical applications. It is designed to handle real-time data feeds with high throughput and low latency. Processing, Storing, and analyzing data streams in real-time. It is a paradigm shift from traditional request-response systems to event-driven architectures.

# Caching Layers

Lives at every layer of the software stack. DNS Resolvers, Browser Cache (client side), CDN, Load Banencer/Reverse Proxy Level Caching, Server side (application layer), Database level, OS caching, Build Time caching (webpack, vite)

# Browser Cache

# Event Driven Architecture

An event-driven architecture can use a publish-subscribe model or an event stream model

publish-subscribe model sends the event to subscribers. When the event is dilivered it can't be replayed.

Is an achitechure pattern which involves a event creator (producrer) sending messages, event broker with handles and transforms the messages, and event consumers which listen for messages and act on them. This is usually done with a message que like Kafka, RabbitMQ, or AWS SQS. Events are durable and strictly ordered. They can be replayed and processed at any time.