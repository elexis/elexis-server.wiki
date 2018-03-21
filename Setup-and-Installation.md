_**WORK IN PROGRESS - DO NOT REFER TO THIS PAGE - DOCUMENTATION BOUND FOR ES 1.6**_

#  Requirements

Elexis-Server (ES) requires an Elexis-Database connection to provide its functionality. Currently ES is not able to set-up an Elexis-Database, hence an existing Elexis installation is required.
As ES does require more than the default Elexis core, also additional Elexis plugins are required.

##  Required Elexis Setup

ES1.6 requires Elexis 3.6 for correct functionality.

# Installation 

ES is available both as download and as docker image. In development we use several development streams. `master` is always the bleeding edge, which might not be appropriate for you. We recommend you to stick to the highest `1.x` version available mentioned.

## Installation via Download 

You may download the ES products from [http://download.elexis.info/elexis-server/](http://download.elexis.info/elexis-server/ "download"), where you have to select your required development stream and the `product` directory contained.

## Installation via Docker

[Docker](www.docker.com) is a software that allows for the distribution of software in form of containers. This is very much like the containers you know in shipping. Docker is available for all major platforms, we however recommend and documen the usage on a Linux system. If setting up a linux system with docker is too complicated for you, you might find a viable solution in the [[#Installation on Synology devices]]

### Installation on Synology devices

Synology features a number of network appliances. This documentation is based on a [Synology DS916+](https://www.synology.com) with operating system DSM6.1.5.

**Prepare the required volume directory**  
1. Using _File Station_  generate a directory elexis in your users _home directory_ under _homes_
2. Adjust the permissions on this directory, such that the following parts will work ![Docker target home directory permissions](images/SetDockerVolumeDirPermission.png "Setting the required permissions for the docker volume")

**Setup docker and an elexis-server container**
1. Install the [Docker package](https://www.synology.com/en-global/knowledgebase/DSM/help/Docker/docker_desc "Docker package")  via the package center
2. Start the docker package by clicking on it in the main-screen
3. Download the newest _medevit/elexis-server_ [docker image](https://hub.docker.com/r/medevit/elexis-server/ "docker image")  and select the `latest` tag. The resulting download will take some time. ![Download medevit/elexis-server image](images/DockerRegistry.png "Download elexis-server image") 
4. The tab _Image_ will now contain an image called _medevit/elexis-server:latest_
5. Select this image, and use the _Launch_ button to create a new container out of the image
6. Name the new image `elexis-server` and subsequently edit _Advanced Settings_ ![Create Docker Container Start](images/CreateElexisServerContainerStart.png "Create Docker Container Start")
7. Switch to _Volume_ and add the required volume directory ![Docker volume bind](images/CreateElexisServerContainerVolume.png "Docker container volume bind") 
8. Switch to _Port Settings_ and add set the local port to static values ![Docker container static port values](images/CreateElexisServerContainerPortSettings.png "Create Docker Container Static Port Settings") 
9. **If** you want to start this system as a **demo system** go to _Environment_ and add the variable `DEMO_MODE` with value `true`. This will effectively override the current settings and activate the demo system. If you remove this variable later on the system will switch back to its original mode.

# Setup 

## Configuring the database connection


# Advanced Setup

## TLS

# TODO

* Really forward 7234 ?
