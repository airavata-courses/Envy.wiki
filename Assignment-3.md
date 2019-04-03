## Travel Guide
* The application takes in just the source address i.e. your home address and the destination address i.e. not the airport but your last endpoint of the travel (hotel, university etc)
* You will be displayed
* * source address to nearest source airport (Uber)
* * nearest source airport to nearest airport from the destination (Flight)
* * destination airport to the destination address (Uber)
* As an end result you will be displayed the cheapest option on the top and if available alternate options below.
* This web app is an effort to automate the process of getting from one place from another with put having to visit multiple sites to do so.

## Milestones and features
1. Dockerize the services.
2. Jenkins CI/CD for deploying the Docker containers.
3. Kubernetes for load balancing and scaling.
4. Load testing using Jmeter.
5. Added a date picker to select a date on the search page.
6. Added a loading animation on all the web pages.
7. Developed a new microservice to return the nearest airport from a given location.

## JMeter testing results
**The throughput/minute for 3 replicas**

|   Requests	|  UI |  Login API	|   Search API	|   Airports API	|   Display API	|
|:--:	|:---:	|:---:	|:---:	|:---:	|:---:	|
|         3000   | 7549  |    7254 |  1772   |    7586 |    1812 |
|         6000  | 9472   |    9846  |    2917 |    10728 |    10818 |
|         9000  |  1040 | 8797 |    1091 |    7849 |    20676 |

**The throughput/minute for 5 replicas**

|   Requests	|  UI |  Login API	|   Search API	|   Airports API	|   Display API	|
|:--:	|:---:	|:---:	|:---:	|:---:	|:---:	|
|         3000   | 5159  |    6259 |  4303   |    6685 |    6807 |
|         6000  | 9478   |    10340  |    2381 |    10575 |    3024 |
|         9000  |  3464 | 3575 |    4714 |    6071 |    7851 |


