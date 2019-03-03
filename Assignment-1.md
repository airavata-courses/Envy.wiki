## Steps to set up an environment for microservices

### UI setup
* install Node.js for npm tools
* Add environment variable NPM_HOME and set path to ${NPM_HOME}/bin
* Create folder UI and clone the below repo inside UI
* `git clone https://github.com/airavata-courses/Envy && cd Envy`
* `git checkout develop_UI && cd Login-Signup/`
* * `npm install`
* * `npm start` for Linux/Mac
* * `npm run start-pc` for windows
* If you face any issues with installation, please delete the node_modules folder and try npm install then npm start.

### Login-Signup backend service setup
* Create folder login_backend and clone the below repo inside login_backend
* `git clone https://github.com/airavata-courses/Envy && cd Envy`
* `git checkout develop_login/signup_service && cd travel/`
* * `npm install`
* * `node index.js` to start the server
* If you face any issues with installation, please delete the node_modules folder and try npm install and then node index.js
* This service is responsible for user profile management, login/signup. 

### Database Setup
* Download [Postgres](https://www.postgresql.org/download/)
* Install Postgres 10.x
* For Linux -
* * Debian Flavour - Follow the instructions mentioned in https://www.postgresql.org/download/linux/ubuntu/
* * KDE Flavour- Follow instructions mentioned in http://postgresguide.com/setup/install.html#for-linux
* Set PATH variable to where you have installed PostgreSQL which would look something like this `C:\Program Files\PostgreSQL\10\bin` 
* Go to command prompt and type `psql -U postgres -h localhost -W`
* Execute commands one by one from initializer.sql file from develop_java_temp branch
* From psql command line run file insert.sql  from develop_java_temp branch `\i <path>\insert.sql` in "api" database.

### Search Service(Java) setup
* Create folder java_service and clone the below repo inside java_service
* `git clone https://github.com/airavata-courses/Envy && cd Envy/`
* `git checkout develop_java_temp && cd starter_envy`
* * Install Java 8 and set JAVA_HOME environment variable
* * Install maven from https://maven.apache.org/download.cgi
* * Installation procedure https://maven.apache.org/guides/getting-started/windows-prerequisites.html
* * Make sure you have the DB ready before proceeding to the next step.
* * `mvn install`
* * `mvn spring-boot:run` - To start the Java Service
* This service takes in the origin, destination and date parameters makes 4 third-party API calls multiple times to get the flights from nearest source and destination airports. It then makes multiple API calls to Uber to get the fare from the given location to the source airport and destination airport to destination location. 
* All these data is saved to a Postgres DB using a unique search id.

### Cheapest Fare(Python) setup
* Please install python 2.7 from https://www.python.org/downloads/release/python-2713/
* Create python_service and clone the below repo inside python_service
* `git clone https://github.com/airavata-courses/Envy && cd Envy/`
* `git checkout develop_Cheapest_Service && cd Pythonstarter`
* Install pip
* * pip install django
* * pip install psycopg2
* * pip install django-cors-headers
* * pip install virtualenv
* * pip install djangorestframework
* * virtualenv venv
* * Make sure you have the db ready before proceeding to the next step.
* `python manage.py runserver` - To start Python service
* This service using the search id from the UI extracts the cheapest cost data from the db and then returns a formatted data to the UI.

### Expected working Services 
#### Please note that our flights API(public third party) sometimes returns invalid data although we are handling it there might still be issues we might not know off. In the next milestone, we are planning to create a DB of airports, flights, fares etc to make this application more responsive.
* #### Login/Signup and trending search service
* * After signing up, you can check the user_travel table in the 'API' DB for your details.
* * Currently, we do not have the feature to display the trending searches.
* #### Search for the flights and cabs
* * rental cars will not work as we are working on requesting API.
* * You might find that for some addresses you will receive an alert 'airport not found'. This is because we are searching for an airport in a 100-mile radius. In the next milestone, we will add dynamically increasing the radius until we find an airport.
* * In the 2nd UI page after logging in, go to google maps, select any location
* * Address format `<Door number, Street, City,><State Zip code>`
* * Please have some patience after this step as we are requesting data from 3 different un-reliable public API's and a few may generate an invalid response which by the way we are handling it.
* #### Display cheapest results.
* * There will be at least one cheapest itinerary displayed on this screen with the carrier name and the fare too.
