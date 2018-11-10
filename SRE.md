# 1. Whats the difference between DevOps and SRE

### DevOps
* Reduce Organizational Silos
* Accept Failure as Normal
* Implement Gradual Change
* Leverage Tooling & Automation
* Measure "Everything"

SRE is a prescriptive way to accomplish the DevOps philosophy and you could say that: `class SRE implements DevOps`
* Share ownership
* SLOs & Blameless PMs
* Reduces costs of failure - canary deploy
* Automate this year's job away
* Measure toil and reliability

# 2. SLIs, SLOs, SLAs, oh my!
We must define what availability is and set level of availability and plan what we do in case of a failure.

SLIs drive SLOs which inform SLAs

* SLIs are **Service Level Indicators** or metrics over time which inform about the health of a service
* SLOs are **Service Level Objectives** which are agreed upon bounds for how often those SLIs must be met.
* SLAs are **business-level agreements** which define the service availability for a customer and the penalties for breaking that availability.


### SLI - Service Level Indicator
#### Request latency
95th percentile latency of homepage request over past 5 minutes < 300 ms

#### Failures per request 
The number of errors / total request < 1%

#### Batch throughput
???

### SLO - Service Level Objectives
SLOs are binding targets for a collection of SLIs
#### Example:
95th percentile homepage SLI will succeed 99.9% over trailing year.


### SLA - Service Level Agreement
Business agreement between a customer and a service provider typically based on SLOs

#### Example:
Service credits if 95th percentile homepage SLI succeeds less than 99.5% over trailing year.


We must define what availability is and set level of availability and plan what we do in case of a failure.



## Monitoring
The simplest way to think about **black-box** monitoring versus **white-box** monitoring is that black-box monitoring is  symptom-oriented and represent active -- not predicted -- problems.

* Tracing 
* Stats/Metrics
* zPages

### Why black-box monitoring is not sufficient
1. Your probe is not real user traffic.
2. Long-tail latency matters.
3. You still need to investigate causes.

### White-box
* Instrumentation



### Services
* [Catchpoint](https://www.catchpoint.com/learn/demos)

### Tools
[Prometheus, instrumenting, metrics]()

### Logging
* [opencensus](https://opencensus.io )

### Opencencus Go
* [grpc/go/](https://opencensus.io/guides/grpc/go/)

### Opencensus Java
* [grpc/java/](https://opencensus.io/guides/grpc/java/)

### Grafana
* [aws cloudwatch](http://docs.grafana.org/features/datasources/cloudwatch/)

### Video
* [GOTO 2017 • How Prometheus Revolutionized Monitoring at SoundCloud • Björn Rabenstein](https://www.youtube.com/watch?v=hhZrOHKIxLw)
* [Playlist: class SRE implements DevOps](https://www.youtube.com/watch?v=uTEL8Ff1Zvk&list=PLIivdWyY5sqJrKl7D2u-gmis8h9K66qoj&index=1)
* [SLIs, SLOs, SLAs, oh my! (class SRE implements DevOps)](https://www.youtube.com/watch?v=tEylFyxbDLE)