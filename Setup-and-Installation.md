_**WORK IN PROGRESS - DO NOT REFER TO THIS PAGE - DOCUMENTATION BOUND FOR ES 1.6**_

#  Requirements

Elexis-Server (ES) requires an Elexis-Database connection to provide its functionality. Currently ES is not able to set-up an Elexis-Database, hence an existing Elexis installation is required.
As ES does require more than the default Elexis core, also additional Elexis plugins are required.

##  Required Elexis Setup

ES1.6 requires Elexis 3.6 for correct functionality.

# Installation 

## Installation via Download 

## Installation via Docker

[Docker](www.docker.com) is a software that allows for the distribution of software in form of containers. This is very much like the containers you know in shipping. Docker is available for all major platforms, we however recommend and document
the usage on a Linux system. If setting up a linux system with docker is too complicated for you, you might find a viable solution in the [[#Installation on Synology devices]]



### Installation on Synology devices

Synology features a number of network applicances. This documentation is based on a [https://www.synology.com Synology DS916+] with operating system DSM6.1.5.

1. Using ''File Station'' generate a directory elexis in your users home directory under ''homes''
2. Adjust the permissions on this directory, such that the following parts will work 
3. Install the Docker package via the package center
4. Start the docker package by clicking it on the main-screen
5. Download the newest medevit/elexis-server docker image and select the ''latest'' tag. The resulting download will take some time.
6. * The tab ''Image'' will now contain an image called ''medevit/elexis-server:latest''

# Setup 

## Configuring the database connection


# Advanced Setup

## TLS
