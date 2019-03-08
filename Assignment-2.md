## Travel Guide
* The application takes in just the source address i.e. your home address and the destination address i.e. not the airport but your last endpoint of the travel (hotel, university etc)
* You will be displayed
* * source address to nearest source airport (Uber)
* * nearest source airport to nearest airport from the destination (Flight)
* * destination airport to the destination address (Uber)
* As an end result you will be displayed the cheapest option on the top and if available alternate options below.
* This web app is an effort to automate the process of getting from one place from another with put having to visit multiple sites to do so.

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
* a. Login/Signup (Node) service running on 149.165.170.100
* b. Search Flights (Java) service running on 149.165.169.49 
* c. Cheapest Flights (Python) service running on 149.165.157.242.
When an application starts, the services are registered to Consul.

## Continuous Integration and Deployment
* You can access Jenkins at 149.165.168.73:8080/
* Make a dummy commit in develop-release-branch in any of the 4 folders (Login-Signup, Pythonstarter, envy-starter, travel)
* Currently it takes some time to build and deploy all the services approximately 5 minutes to build each service.


## Test cases to verify
You can access the application at http://149.165.168.73:3001
* User Signup: User should be able to signup and move on the search page.
* User login: User should be able to log in the application.
* Search Page: The user should enter the address in this format <Door number, Street, City,><State Zip code>
* * Please have some patience after this step as we are requesting data from 3 different un-reliable public API's and a few may generate an invalid response which by the way we are handling it. Please do not press submit multiple times as that may result in sending multiple requests.
* * Enter date in a specified (YYYY-MM-DD) manner.
* Display cheapest search page: This page will automatically load after searching for the cheapest trip. 

## Known issues
* When display cheapest fare is refreshed, you might get an error. We are trying to fix it.
* The date returned is not correct, the API is sending us the wrong data. We have scrapped Expedia website to give us more reliable results and will add it in the next assignment.