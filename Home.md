# Travel Guide
An End to End transport booking platform
## Napkin Diagram
![Napkin diagram](https://github.com/airavata-courses/Envy/blob/develop_search_service/napkin_dia.png)
## Architecture Diagram
![Architecture diagram](https://github.com/airavata-courses/Envy/blob/master/architecture.png)

## Steps to set up environment for micro service


### Postgres DB setup
* Install postgres 10.X version.
* Run [DB creation and initialization](https://github.com/airavata-courses/Envy/blob/develop_java_temp/airport_index.sql)
* In postgres command line run the above sql file `\i '<airport_index.sql>'`


### Java Setup
Install Java 8 and set JAVA_HOME environment variable
Install Maven by following: 
https://maven.apache.org/install.html

### Python Setup
* Install Django by referring:
https://docs.djangoproject.com/en/2.1/topics/install/
* Install Python 2.7

## Mac and Windows
[Python and pip installation](https://github.com/BurntSushi/nfldb/wiki/Python-&-pip-Windows-installation)
[Python installtion](https://www.python.org/downloads/mac-osx/)
[Pip Installation](curl https://bootstrap.pypa.io/get-pip.py > get-pip.py)
[Get the pip](sudo python get-pip.py)
* Run the following commands 
* pip install django
* pip install psycopg2
* pip install djangorestframework
* pip install django-cors-headers


### UI setup
* Add environment variable NPM_HOME and set path to ${NPM_HOME}/bin
* git clone `git@github.com:airavata-courses/Envy.git`
* cd ./Envy
* git checkout develop_UI and goto folder Login-Signup
* * npm install
* * npm start
* If you face any issues with installation, please delete the node_modules folder and try npm install then npm start.

### Login-Signup backend service setup
* git clone `git@github.com:airavata-courses/Envy.git`
* cd ./Envy
* git checkout develop_login/signup_service
* * npm install
* * node index.js
* If you face any issues with installation, please delete the node_modules folder and try npm install and then node index.js

### Search Service(Java) setup
* git clone `git@github.com:airavata-courses/Envy.git`
* git checkout develop_java_temp
* cd starter_envy
* mvn install
* mvn spring-boot:run - To start the Java Service

### Cheapest Fare(Python) setup
* git clone `git@github.com:airavata-courses/Envy.git`
* git checkout develop_Cheapest_Service
* cd Pythonstarter
* python manage.py makemigrations
* python manage.py migrate
* python manage.py runserver - To start Python service