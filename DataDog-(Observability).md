### Challanges
* [yuri-shkuro-on-observability-challenges-in-microservices-and-cloud-native-applications](https://hub.packtpub.com/yuri-shkuro-on-observability-challenges-in-microservices-and-cloud-native-applications/)
##### Metrics
It goes like this: “Once upon a time…something bad happened. The end.” How do you like this story? 

Metrics, or stats, are numerical measures recorded by the application, such as counters, gauges, or timers. Metrics are very cheap to collect, since numeric values can be easily aggregated to reduce the overhead of transmitting that data to the monitoring system. They are also fairly accurate, which is why they are very useful for the actual monitoring (as the dictionary defines it) and alerting.

Yet the same capacity for aggregation is what makes metrics ill-suited for explaining the pathological behavior of the application. **By aggregating data, we are throwing away all the context we had about the individual transactions**.

##### Logs
In order to reconstruct the flight of the request from the many log streams, we need powerful logs aggregation technology and a **distributed context propagation capability** to tag all those logs in different processes with a **unique request id** that we can use to stitch those requests together. **We might as well be using the real distributed tracing infrastructure at this point!** Yet even after tagging the logs with a unique request id, we still cannot assemble them into an accurate sequence, because the timestamps from different servers are generally not comparable due to clock skews.

### Tracing
* [opentracing](https://opentracing.io/)

### Books
* [mastering-distributed-tracing](https://www.packtpub.com/networking-and-servers/mastering-distributed-tracing)

### Opentracing
* [specification](https://opentracing.io/specification/)
* [Go code example](https://github.com/opentracing-contrib/examples/blob/master/go/trivial.go)
* [Tracing for Go stdlib](https://github.com/opentracing-contrib/go-stdlib)

### Opencensus
* [instrument-opencensus-opentracing-and-openmetrics/](https://www.datadoghq.com/blog/instrument-opencensus-opentracing-and-openmetrics/)
* [2018/03/how-google-uses-opencensus-internally](https://opensource.googleblog.com/2018/03/how-google-uses-opencensus-internally.html)
* [projects/list/cloud](https://opensource.google.com/projects/list/cloud)

### Video
* [Visualizing Distributed Systems with Statemaps - Bryan Cantrill, Joyent](https://www.youtube.com/watch?v=U4E0QxzswQc&feature=youtu.be)