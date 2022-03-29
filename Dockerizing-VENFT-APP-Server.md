### Introduction

Docker is a high-level virtualization platform that lets you package software as isolated units called containers. Containers are created from images that include everything needed to run the packaged workload, such as executable binaries and dependency libraries. Images are defined in Dockerfiles. These resemble sequential scripts that are executed to assemble an image. 

**Dockerfiles **can include several kinds of instructions, such as **RUN**, to execute a command in the container’s file system, and **COPY **to add files from your host.

FROM ubuntu:latest
COPY /source /destination
RUN touch /example-demo

Three instructions are used here: FROM, which defines the base image from which yours will inherit; COPY, which lets you add files from your host to paths inside the container; and RUN, which is a pass-through for executing commands inside the container’s file system.

### Steps

* Install docker based on the targe operating system: https://docs.docker.com/get-docker/

* Clone or Download the latest code from Github: https://github.com/fyziktom/VirtualEconomyFramework

* Build the solution.

* Execute the following command from the root folder of the solution to create the image

> * docker build -t venftappserver -f venftapp-server\Dockerfile .
> > * -t – represents tag. Venftappserver is the tag in this case
> > * -f – represents the docker file location


* Run the following command after the image is created at step #4.

> * docker run -d -p 8080:80 --name DockerizedVENFTAppServer venftappserver

> > * -p – represents port mapping and specifies what port on the host machine to map the port the app is listening on in the container. 8080 is exposed and will be used to access the application. This port is mapped to port 80 within the container. 
> > * --name – assigns a name to the container, DockerizedVENFTAppServer in this case.
> > * -d,  - runs container in background and prints containerID

* Open the application using localhost:8080/swagger/index.html 

### Overriding Appsettings.json

To bind mount a volume to override Appsettings.json from host to the container execute the following command

docker run -d --name=DockerizedVENFTAppServerAppSettings -p 8080:80 -v /d/RSqr/CORUZANT/Temp/appsettings.json:/app/appsettings.json venftappserver

-v :  Bind mount a volume <<**file path on the host machine**>>:<<**file path on the container**>>

### Best Practices

**1. Scan for Security Vulnerabilities**

> **Do**: Perform active scans of your Docker images to identify key vulnerabilities. Several tools are available, including Docker Scan, which is built into the Docker CLI.

> **Why**: Scans assess the operating system packages installed in the image and match them against known lists of Common Vulnerabilities and Exposures (CVEs). Suggested remediation steps are provided for each detected problem.

> **Benefit**: Avoids issues slipping into production. 

> **DEVOPS Note**: Add a scan to the image build stage of your CI pipeline to help protect us from developers unwittingly adding risky packages to your image.

