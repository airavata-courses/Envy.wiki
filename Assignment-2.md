## Architecture Diagram
![](https://github.com/airavata-courses/Envy/blob/master/Architecture_modified.png)

## Goals
1. Implement Service Discovery
2. Deliver CI/CD

### Tasks Accomplished
1. Implemented Service Discovery of Microservices using Consul
2. Accomplished CI/CD using Jenkins

### Service Discovery
We are using Consul to register and discover the micro-services. The self-registration pattern is used wherein each microservice will register itself as an agent and join the master by Consul join. When the Client application is instantiated, it will get the URI of each micro-service from Consul to identify the IP address of the instance at which the micro-service is running.
1. We have 4 instances with Consul server running on 149.165.168.73.
2. Every micro-service is running on different distance viz.
a. Login/Signup (Node) service running on 149.165.170.100
b. Search Flights (Java) service running on 149.165.169.49 
c. Cheapest Flights (Python) service running on 149.165.157.242.
When an application starts, the services are registered to Consul.



## Continuous Integration and Deployment



## Test cases to verify
