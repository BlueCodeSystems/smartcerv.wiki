## SmartCerv Server Technology Stack
* OpenMRS - Provides patient level information
* Apache Kafka -  Stream buffer for ingesting information sent from the client android application.
* Middleware - Rest API controller, data flow, Security mediator 

## Server Installation

1. Install OpenMRS 2 - https://wiki.openmrs.org/display/docs/Installing+OpenMRS+2.x
2. Install Apache Kafka -  https://kafka.apache.org/quickstart
3. Install Middleware
    * Git clone repository - https://github.com/BlueCodeSystems/openmrs-middleware
    * Create and execute bash script with the following configuration
```
#!/bin/sh

PROJECT_DIR=/var/lib/workspace/openmrs-middleware
export PORT=8888
export MYSQL_PORT=3306
export MYSQL_HOST=127.0.0.1
export MYSQL_USERNAME=user
export MYSQL_USER_PASSWORD=XXXXXXX
export KAFKA_BROKER=localhost:9092
export OPENMRS_MYSQL_DATABASE=openmrs
export OPENMRS_SITE=https://openmrs.domain.com/openmrs/
export OPENMRS_ADMIN_USERNAME=admin
export OPENMRS_ADMIN_PASSWORD=XXXXXXXX
export SECRET_KEY=Pvsdzbsfdbgsd49w4KlW7fds4giFvdsfsujOaOYX
export SESSION_EXPIRATION=50000000
cd $PROJECT_DIR
npm install
npm start

```
    


## Mobile Application
Download the latest apk [here](https://smartcerv.s3-eu-west-1.amazonaws.com/smartcerv-1.0-SNAPSHOT.apk)

## Development and Github model
