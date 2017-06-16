### Local Deployment
The easiest way to get this service running locally on your machine is to pull an image of it from the NMDP docker hub. The following command will do just that.
```
docker pull nmdpbioinformatics/service-gfe-submission
```
It's important to note, this command will _only_ allow you to run the service on your local machine. It will not give you access to any of the code that makes up this service. If you are interested in making modifications to this code base follow the instructions below. 

### Depolyment for Local Development
If you are interested in accessing the source code for the GFE service you will need to clone it's repository. Issue the following command to clone the GFE service repo.
```
git clone https://github.com/nmdp-bioinformatics/service-gfe-submission.git
```
This command will copy the GFE service repo into it's own directory on your machine. The directory will be named ```service-gfe-submission```. Move to the docker directory nested inside service-gfe-submission with ```cd service-gfe-submission/docker```. From there you will be able to build the docker image with the Dockerfile.
```
# This command will take a while the first time as it has to build all the required images
docker build -t service-gfe-submssion:latest . 
```
To check to make sure your image was built or pulled successfully, issue the ```docker images -a``` command and look for an image named _service-gfe-submission_.
**Note:** If you pulled the image it will be named nmdp-bioinformatics/service-gfe-submission
## Running the service
Regardless of whether you built the service locally or pulled an existing image of it from the NMDP docker hub, you will need to run the image in it's own container in order to access it through your localhost. The following command will run the GFE image in it's own container.
```
# The -d flag runs the service in "detached-mode" (in the background)
# The -p flag specifies which port to expose on your machine
docker run -d --name service-gfe-submission -p 8080:5050 nmdpbioinformatics/service-gfe-submission
```
You can ensure the docker container was executed successfully by issuing the ```docker ps -a``` command and looking for a container labeled _service-gfe-submission_.
**Note:** If you cloned the repo and built the image instead of pulling it you will need to truncate the image name in the above run command to be just _service-gfe-submission_.

The service should then be accessible at [https://localhost:8080/](https://localhost:8080/)

For more detailed information regarding Docker deployment for development and production purposes check out [http://service-gfe-submission.readthedocs.io/en/latest/docker.html](http://service-gfe-submission.readthedocs.io/en/latest/docker.html)

More information on the publicly available docker image is available here [https://hub.docker.com/r/nmdpbioinformatics/service-gfe-submission/](https://hub.docker.com/r/nmdpbioinformatics/service-gfe-submission/)