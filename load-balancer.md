### Traefik
* [Traefik Basics](https://docs.traefik.io/basics/)
* [traefik-reverse-proxy-tutorial-for-docker](https://www.smarthomebeginner.com/traefik-reverse-proxy-tutorial-for-docker/)
* [GitHub](https://github.com/containous/traefik)
* [using-traefik-with-tls-on-kubernetes](https://medium.com/@patrickeasters/using-traefik-with-tls-on-kubernetes-cb67fb43a948#.q501sa7dk)
* [user-guide/kubernetes](https://docs.traefik.io/user-guide/kubernetes/)
* [benchmarks](http://docs.traefik.io/benchmarks/)

### General
* [load-balancing-methods](http://www.loadbalancer.org/blog/load-balancing-methods)
* [What is Direct Server Return?](http://community.brocade.com/t5/vADC-Docs/Techniques-for-Direct-Server-Return-with-Stingray-Traffic/ta-p/73741)

### Maglev Google
* [Maglev: A Fast and Reliable Software Network Load Balancer](http://static.googleusercontent.com/media/research.google.com/sv//pubs/archive/44824.pdf)
*  Availability and reliability are enhanced as the system provides N+1 redundancy.
* The system as a whole must also provide connection persistence: packets belonging to the same connection should always be directed to the same service endpoint.
* Maglev associates each Virtual IP address (VIP) with a set of service endpoints and announces it to the router over **BGP**;
* When the router receives a VIP packet, it forwards the packet to one of the Maglev machines in the cluster through **ECMP**, since all Maglev machines announce the VIP with the same cost.
* When the Maglev machine receives the packet, it selects an endpoint from the set of service endpoints associated with the VIP, and encapsulates the packet using **Generic Routing Encapsulation (GRE)** with the outer IP header destined to the endpoint.
* We use **Direct Server Return (DSR)** to send responses directly to the router so that Maglev does not need to handle returning packets, which are typically larger in size.
* Each Maglev machine contains a controller and a forwarder.
* On each Maglev machine, the controller periodically checks the health status of the forwarder. Depending on
the results, the controller decides whether to announce or withdraw all the VIPs via BGP
* The forwarder receives packets from the **NIC (Network Interface Card)**, rewrites them with proper
**GRE/IP** headers and then sends them back to the NIC. The Linux kernel is not involved in this process
* Weengineered it to forward packets at line rate – typically **10Gbps** in Google’s clusters today. This translates to 813Kpps (packets per second) for 1500-byte IP packets.  Assuming IP packet size is **100 bytes** on average, the forwarder must be able to process packets at **9.06Mpps**
* When Maglev is started, it pre-allocates a packet pool that is shared between the NIC and the forwarder
* We pin each packet thread to a dedicated CPU core to ensure best performance.
*  Normally it takes the packet thread about 350ns to process each packet on our standard servers.
* The maximum number of packets that Maglev can buffer is the size of the packet pool; beyond that the packets will be dropped by the NIC
* Assuming the packet pool size is 3000 and the forwarder can process 10Mpps, it takes about 300µs to process all buffered packets. Hence a maximum of 300µs delay may be added to each packet if Maglev is heavily overloaded.
* For connection-oriented protocols such as TCP, it is critical to send all packets of a connection to the same backend.
* With these considerations in mind, we developed a **new consistent hashing algorithm**, which we call **Maglev hashing**
*  For example, if a large datagram is split into two fragments, the first fragment will contain both L3 and L4 headers while the second will only contain the L3 header. Thus when Maglev receives a non-first
fragment, it cannot make the correct forwarding decision based only on that packet’s headers.
* Since all fragments belonging to the same datagram contain the same 3-tuple, they are guaranteed
to be redirected to the same Maglev. We use the **GRE** recursion control field to ensure that fragments are only redirected once.

### Gorb
* [IPVS](http://www.linuxvirtualserver.org/software/ipvs.html)
* [gorb - Go Routing and Balancing](https://github.com/kobolog/gorb)
* [kernel-load-balancing-for-docker-containers-using-ipvs](https://blog.codeship.com/kernel-load-balancing-for-docker-containers-using-ipvs/)
* [IPVS for Docker containers](https://www.dropbox.com/s/5fwfgsjeln6wvdl/IPVS%20DockerCon%20EU%202015.pdf?dl=0)
* [ipvs-for-docker-containers](http://www.slideshare.net/kobolog/ipvs-for-docker-containers)
* [2009/05/balancing-traffic-across-data-centres-using-lvs](http://opensourceforu.com/2009/05/balancing-traffic-across-data-centres-using-lvs/)
* [LVS-HOWTO.performance.html](http://www.austintek.com/LVS/LVS-HOWTO/HOWTO/LVS-HOWTO.performance.html)

## Seesaw
* [2016/01/seesaw-scalable-and-robust-load](http://google-opensource.blogspot.se/2016/01/seesaw-scalable-and-robust-load.html)
* [github - google/seesaw](https://github.com/google/seesaw)
* [seesaw-101-scalable-and-robust-load-balancing](https://medium.com/@eric.ahn/seesaw-101-scalable-and-robust-load-balancing-1-36c1846b3b0c#.dyw9ocdzm)

### ECMP
* Network routers distribute packets evenly to the Maglev machines via Equal Cost Multipath (ECMP) 

### Kernel bypass
* [cloudflare.com/kernel-bypass](https://blog.cloudflare.com/kernel-bypass/)
* [netmap](http://info.iet.unipi.it/~luigi/netmap/)
* [pfq - Functional Networking Framework for Multi-Core Architectures](https://github.com/pfq/PFQ)
* [kernel-bypass-networking](http://lukego.github.io/blog/2013/01/04/kernel-bypass-networking/)

### Vulcand 
* [vulcand doc](http://vulcand.github.io/#documentation)