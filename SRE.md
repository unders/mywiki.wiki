## Site Reliability Engineering - SRE

### Define availability
* SLI - Service Level Indicator
### Level of availability (not 100%)
### Plan in case of failure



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
* [SLIs, SLOs, SLAs, oh my! (class SRE implements DevOps)](https://www.youtube.com/watch?v=tEylFyxbDLE)