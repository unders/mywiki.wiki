
### Tail Latency effects on a distributed system
Assume each microservice has `1 ms` average latency, but the `99th` percentile is `1s`. A transaction touching just one of these services has a `1%` chance to take ≥ `1s`. A transaction touching `100` of these services has `1 – (1 – 0.01)*100 = 63%` chance to take ≥ `1s`.
* [yuri-shkuro-on-observability-challenges-in-microservices-and-cloud-native-applications/](https://hub.packtpub.com/yuri-shkuro-on-observability-challenges-in-microservices-and-cloud-native-applications/)

### Latency
* [latency-numbers-everyone-should-know](http://softwareyoga.com/latency-numbers-everyone-should-know)
* [the-story-of-one-latency-spike](https://blog.cloudflare.com/the-story-of-one-latency-spike/)
* [revenge-listening-sockets](https://blog.cloudflare.com/revenge-listening-sockets/)
* [how-to-receive-a-million-packets](https://blog.cloudflare.com/how-to-receive-a-million-packets/)
* [how-to-achieve-low-latency](https://blog.cloudflare.com/how-to-achieve-low-latency/)
* [Analysis of Linux UDP Sockets
Concurrent Performance](http://www.jcc2014.ucm.cl/jornadas/WORKSHOP/WSDP%202014/WSDP-4.pdf)
* [Intel ethernet-controllers-latency-appl-note.pdf](http://www.intel.com/content/dam/doc/application-note/82575-82576-82598-82599-ethernet-controllers-latency-appl-note.pdf)

### Performance
* [kernel.org/doc/Documentation/networking/scaling.txt](https://www.kernel.org/doc/Documentation/networking/scaling.txt)