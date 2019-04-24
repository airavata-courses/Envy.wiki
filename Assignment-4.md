# Travel-Guide
* This web app is an effort to automate the process of getting from one place from another without having to visit multiple sites to do so.
## Architecture Diagram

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

## Challenges faced
* Cors issue when added HA-Proxy to the architecture.
* Manage session in React.
* Issue faced when 2 similar UI instance pods have different docker image version which produces weird UI complications.