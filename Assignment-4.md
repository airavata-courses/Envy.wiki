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
* Used HA-Proxy on IU on a different network.
* Setup Blue-Green deployment on Kubernetes for IU and TACC.
* Setup CI/CD to build and deploy Blue-Green Branches for each microservice.

## Detailed Information
* We used OpenID connect protocol for Authentication. We used the Google OAuth2 for authentication. 
* We've set up a High Availablity Proxy application on an instance of IU and TACC.
* * TACC URL `http://129.114.16.176:30002/`
* * IU URL `http://149.165.170.230:30002/`
* * HA-Proxy Stats `http://149.165.171.47/haproxy?stats`
### Blue-Green 
* Each microservice has its own Blue deployment and Green deployment yaml file. 
* Our Kubernetes cluster consists of 8 pods for each microservice i.e. 4 green pods and 4 blue pods. 
* We have set up Jenkins pipeline for each variant i.e. blue and green of the microservices on IU and reused the Pipeline for TACC deployments. 
* The Jenkins pipeline will build and deploy whenever a new commit is pushed to any of the branches. Whenever a commit is made Jenkins will apply the latest deployment on the kubernetes master.
* UI
* * Blue Jenkins URL `http://149.165.168.73:8080/job/pipeline2-blue/`
* * Green Jenkins URL `http://149.165.168.73:8080/job/pipeline2-green/`
* Authentication Service and Airport service
* * Blue Jenkins URL `http://149.165.168.73:8080/job/pipelineNode-blue/`
* * Green Jenkins URL `http://149.165.168.73:8080/job/pipelineNode-green/`
* Search service
* * Blue Jenkins URL `http://149.165.168.73:8080/job/pipelineJava-blue/`
* * Green Jenkins URL `http://149.165.168.73:8080/job/pipelineJava-green/`
* Display Service
* * Blue Jenkins URL `http://149.165.168.73:8080/job/pipelinePython-blue/`
* * Green Jenkins URL `http://149.165.168.73:8080/job/pipelinePython-green/`

### Testing Blue-Green Deployments
* You can either commit in one of the blue or green branches. 
* * Log in to `149.165.170.230` (IU) and `129.114.16.176` (TACC) (Please mail us your public key)
* * Execute this command `kubectl describe services` and see the colour in Annotations for that particular service.
* You can also log in to `149.165.170.230` (IU) and `129.114.16.176`(TACC) . Please execute the below shell scripts in both the vm's.
* * run `sh execute_node-blue.sh` or `sh execute_node-green.sh` and check the service annotation for `ui-node`.
* * run `sh  execute_authenticate_blue.sh` or `sh execute_authenticate_green.sh` and check the service annotation for `node-server` and `airport-server`.
* * run `sh execute_search_green.sh` or `sh execute_search-blue.sh` and check the service annotation for `search-server`.
* * run `sh execute_display-blue.sh` or `sh execute_display-green.sh` and check the service annotation for `display-server`

## Test for services
* Authentication service [Click here](http://149.165.171.47:30015/)
* Nearest Airport Service [Click here](http://149.165.171.47:30045/findAirports?latitude=19.9990867&longitude=-78.2417834&state=PA)
* Search Service [Click here](http://149.165.171.47:30025/getAirport?origin=Bloomington&destination=Chicago&date=2019-05-12&search_id=112231)
* Display Service [Click here](http://149.165.171.47:30035/getiternary/?search_id=112231)

## Challenges faced
* Cors issue when added HA-Proxy to the architecture.
* Manage session in React.
* Issue faced when 2 similar UI instance pods have different docker image version which produces weird UI complications.
* Issues faced initially while calling node service(nearest airport) through Java.