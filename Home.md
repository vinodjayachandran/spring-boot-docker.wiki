## Maven Build the code :
  mvn install
## Run the Spring Boot application :
  java -jar target/spring-boot-docker-0.1.0.jar
## Verification :
  http://localhost:8080
## Docker

1. [Docker Build](https://docs.docker.com/engine/reference/commandline/build/#tag-an-image--t)
  
  `docker build -t {Docker_Hub_Username}/{Docker_Hub_RepoName}:{Tag} .`
  
  **Example** : `docker build -t vinodjayachandran/spring-boot-docker:1.0 . `

2. On successful execution of above command, it will create a docker image in your local which you can verify with the below command. It will list the set of images on your machine.

  `docker images`

3. Run docker image locally on a container

4. Verify if the container is up

5. Push the docker image to docker hub

6. Build and push from Git master branch
