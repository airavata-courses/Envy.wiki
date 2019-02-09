# Travel Guide
An End to End transport booking platform
## Napkin Diagram
![Napkin diagram](https://github.com/airavata-courses/Envy/blob/develop_search_service/napkin_dia.png)
## Architecture Diagram
![Architecture diagram](https://github.com/airavata-courses/Envy/blob/master/architecture.png)

## Steps to set up an environment for microservices

### UI setup
* install Node.js for npm tools
* Add environment variable NPM_HOME and set path to ${NPM_HOME}/bin
* `git clone https://github.com/airavata-courses/Envy && cd Envy`
* `git checkout develop_UI && cd Login-Signup/`
* * npm install
* * Open package.json and replace line number 21 with `"start": "set PORT=3001 && react-scripts start",)`
* * npm start
* If you face any issues with installation, please delete the node_modules folder and try npm install then npm start.

### Login-Signup backend service setup
* `git clone https://github.com/airavata-courses/Envy && cd Envy`
* `git checkout develop_login/signup_service && cd travel/`
* * npm install
* * node index.js
* If you face any issues with installation, please delete the node_modules folder and try npm install and then node index.js

### Database Setup
* Download [Postgres](https://www.postgresql.org/download/)
* Install Postgres 10.x
* Set PATH variable to something like this `C:\Program Files\PostgreSQL\10\bin` 
* psql -U postgres -h localhost -W
* Execute commands from initializer.sql file from davalop_java_temp branch
* From psql command line run file insert.sql  from davalop_java_temp branch `\i <path>\insert.sql`

### Search Service(Java) setup
* `git clone https://github.com/airavata-courses/Envy && cd Envy/`
* `git checkout develop_java_temp && cd starter_envy`
* * Install Java 8 and set JAVA_HOME environment variable
* * Install maven from https://maven.apache.org/download.cgi
* * Installation procedure https://maven.apache.org/guides/getting-started/windows-prerequisites.html
* * Make sure you have the db ready before proceeding to the next step.
* * mvn spring-boot:run - To start the Java Service

### Cheapest Fare(Python) setup
* `git clone https://github.com/airavata-courses/Envy && cd Envy/`
* `git checkout develop_Cheapest_Service && cd Pythonstarter`
* Install pip
* * pip install django
* * pip install psycopg2
* * pip install django-cors-headers
* * pip install virtualenv
* * virtualenv venv
* * Make sure you have the db ready before proceeding to the next step.
* python manage.py runserver - To start Python service

### Expected working Services 
* Login/Signup service
* * After signing up, you can check the user_travel for your details.
* Search for the flights and cabs
* * In the 2nd UI page after logging in, go to google maps, select any location
* * Address format `<Door number, Street, City,><State Zip code>`
* * Please have some patience after this step as we are requesting data from 3 different un-reliable public api's and a few may generate invalid response which by the way we are handling it.
* Display cheapest results.
* * There will be at least one cheapest itenary displayed on this screen with the carrier name and the fare too.