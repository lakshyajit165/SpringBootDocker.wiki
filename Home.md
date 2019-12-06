### Commands Used after creating the Dockerfile
 - Build the springboot project: `mvn clean`
 - To build the docker image: `docker build -f Dockerfile -t dockerdemo`
 - (dockerdemo is the name provided to the image)
 - To run a container out of the image generated: `docker run --name dockerdemo -p 8000:8000 dockerdemo`
 - (1st dockerdemo is the name given to the container, second dockerdemo is the name of the image)




