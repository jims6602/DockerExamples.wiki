# Images Commands 
### List all Docker Images
`docker images -a` 

# Containers  Commands 
## List All Running Docker Containers
`docker ps `   
## List All Docker Containers
`docker ps -a` 
## Start a Docker Container
`docker start <container name>`  
## Stop a Docker Container
`docker stop <container name>`  
## Kill All Running Containers
`docker kill $(docker ps -q)`  
## View the logs of a Running Docker Container
`docker logs <container name>`  
## Login into the container
`docker exec -it  <container-id> /bin/bash`