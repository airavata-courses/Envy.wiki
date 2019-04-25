# Travel-Guide
* This web app is an effort to automate the process of getting from one place from another without having to visit multiple sites to do so.
* You can access the website here [Travel-Guide](http://js-171-47.jetstream-cloud.org)

## Architecture Diagram
![Architecture diagram](https://github.com/airavata-courses/Envy/blob/master/Architecture%20(3).png)

## New Features and improvements
* Re-designed website with session management and intuitive alerts.
* Added Google OAuth for authentication.
* Added a new service to support java service .i.e returns at most 2 nearest airports.

## Tasks Accomplished
* OpenID Connect for Authentication.
* Deployed all services across IU and TACC data centres. 
* Used HA-Proxy on IU and TACC.
* Setup Blue-Green deployment on Kubernetes for IU and TACC.
* Setup CI/CD to build and deploy Blue-Green Branches for each microservice.

## Detailed Information
* We used OpenID connect protocol for Authentication. We used the Google OAuth2 for authentication. 
* We've set up a High Availablity Proxy application on an instance of IU and TACC.
* * TACC URL `http://129.114.16.176:30002/`
* * IU URL `http://149.165.170.230:30002/`
* * HA-Proxy Stats `http://149.165.171.47/haproxy?stats`

## Test for services
* Authentication service [Click here](http://149.165.171.47:30015/)
* Nearest Airport Service [Click here](http://149.165.171.47:30045/findAirports?latitude=19.9990867&longitude=-78.2417834&state=PA)
* Search Service [Click here](http://149.165.171.47:30025/getAirport?origin=Bloomington&destination=Chicago&date=2019-05-12&search_id=1122318)
* Display Service [Click here](http://149.165.171.47:30035/getiternary/?search_id=1122318)

## Challenges faced
* Cors issue when added HA-Proxy to the architecture.
* Manage session in React.
* Issue faced when 2 similar UI instance pods have different docker image version which produces weird UI complications.