#Data Ingestor Milestone 2
**Data Ingestor URL:** 
Production URL: http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:8085/SG_MICROSERVICE_DATAINGESTOR/

Test Server URL: http://ec2-35-160-137-157.us-west-2.compute.amazonaws.com:8085/SG_MICROSERVICE_DATAINGESTOR/

Use your Google credentials to login. Authentication will be done using OAuth 2.0. After successful login, fill the form which consists of NEXRAD station name, data and time to generate URL. After submitting the form, generated Amazon's NEXRAD URL will be displayed. 

##Docker

**Data Ingestor Dockerhub Link:** https://hub.docker.com/r/kedargn/dataingestor/

For milestone 2, Data Ingestor is running inside Docker container. 
* Dockerfile contains the instructions for docker image.
* Travis CI build the docker image according the Dockerfile and pushes it to Dockerhub.
* Travis CI invokes Amazon Code Deploy. Amazon Code Deploy in turn invokes scripts/install.sh & scripts/before_install.sh script. 
* scripts/before_install.sh kills the removes data ingestor's docker image and container, if it exists.
* scripts/install.sh script pulls the docker image from Dockerhub and runs it inside docker container in Amazon EC2 instance.


