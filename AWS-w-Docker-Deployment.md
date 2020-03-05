# Intro and Purpose
## Describe your Project:
In this project I have created EC2 instance on Amazon with a later version of Ubuntu pre-defined AMI. Then installed Ruby on Rails onto this instance. After this I have deployed my project R1 rails project PhotoSite on it. Once this part is done. I have installed Docker software on ec2, then deployed Project R1 into this Docker Container and created the image of the Project
## Discuss how your group discovered how to create a Docker Container and show how it was made
1. I have installed the Docker software on ec2.
1. Then downloaded the “get-docker.sh” script from “https://get.docker.com” using the “curl” browser.
1. Once the docker got installed I deployed Photosite inside a Docker container containing its dependencies. Defining dependencies is done using a file called Dockerfile.
1. Then generated the Rails skeleton app using docker-compose and docker image got built.

# Demonstration of Application working
## SHOW A SEPERATE SCREEN SHOT FOR each new screen a user sees in using your application on the EC2 deployment featuring YOUR personal Docker Container in YOUR AWS account
<img width="1280" alt="Screen Shot 2020-03-04 at 10 41 40 PM" src="https://user-images.githubusercontent.com/31697090/75955012-e7196680-5e69-11ea-92c0-38904bd77e65.png">

<img width="1280" alt="Screen Shot 2020-03-04 at 10 42 24 PM" src="https://user-images.githubusercontent.com/31697090/75955261-555e2900-5e6a-11ea-9b7f-3b639034b5cd.png">
