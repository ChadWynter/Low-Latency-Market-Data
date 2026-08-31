Initial Design for software only implemenation: 

server application: 
1) receive multicast udp messages
1.5) Set GPIO pin to measure latency
2) Parses binary message to object
2.5) Set GPIO pin to measure latency
3) Places order to be picked up by order book application


Order book application: 
1) Make multithreaded? Investigate benefits / drawbacks
2) Pick up order from parser buffer
2.5) Set GPIO pin to measure latency
3) executes order
