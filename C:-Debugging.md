### Checking Logs
It is easy to check the health of your service with the docker logs command. Once you have issued the run command and a new container has been executed successfully you can see exactly what the service is doing as it boots up and runs. The logs will alert you of any errors that occurred in the run process; out of memory, timeout, etc. Logs will also alert you when the service is up and running and just how long it took. To check the logs of your GFE service, following the run command, issue
```
# The -f flag tells your console to follow the logs
docker logs -f service-gfe-submission
```
You can terminate the logs the with Control-c.

### Managing Images and Containers
If you wish to stop and delete a running docker container or simply delete a currently stopped docker container issue the ```docker ps -a``` command to list all of the containers on your machine, stopped or running. Copy the container IDs you wish to delete and run the following commands.
```
docker kill {Container IDs separated by blank space}
docker rm {Container IDs separated by blank space}
```
This can be helpful as new releases of the GFE service are released. Any new version you pull will have to be ran on different ports unless you delete the old containers. 
 
Images can be easily deleted with the ```docker rmi {image IDs separated by blank space}``` command. To obtain the IDs of the images issue the ```docker images``` command.

If you encounter an error while trying to run the service try issuing the following command.
```
docker run --rm -it service-gfe-submission:latest /bin/bash
```
This allows you to enter the image through bash and access all of the files and programs installed on the image. If something is failing when you try to run the service, then try and run the service from within the image.

