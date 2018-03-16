Welcome to the docker_commands wiki!

am learning below from safari learning path 
LEARNING PATH: Docker: Application Deployment with Docker -- Randall SmithCarol Quadros

Creating docker host using docker machine in AWS
docker-machine create --amazonec2-access-key AKIAIQVVND2GIQKRNBEA --amazonec2-secret-key oHvW5FExDdRpHloM0vxRG64p83NaNVTGl/8Qw0pI --driver amazonec2 amazonec2-region us-west-2 aws-demo

Docker is up and running!
To see how to connect your Docker Client to the Docker Engine running on this virtual machine, run: docker-machine env aws-demo

[vidguru@guru aws_play]$ docker-machine env aws-demo

export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://54.218.1.208:2376"
export DOCKER_CERT_PATH="/home/vidguru/.docker/machine/machines/aws-demo"
export DOCKER_MACHINE_NAME="aws-demo"
# Run this command to configure your shell: 
# eval $(docker-machine env aws-demo)

docker-machine ls
NAME       ACTIVE   DRIVER      STATE     URL   SWARM   DOCKER   ERRORS
aws-demo            amazonec2   Timeout 

===========================
https://help.bittitan.com/hc/en-us/articles/115008255268-How-do-I-find-my-AWS-Access-Key-and-Secret-Access-Key-

How do I find my AWS Access Key and Secret Access Key?​
Answer:

In order for UserActivation to access your Amazon Web Services (AWS) account automatically, the Access Key and the Secret Access Key are required. The Access Key and the Secret Access Key are not your standard user name and password, but are special tokens that allow our services to communicate with your AWS account by making secure REST or Query protocol requests to the AWS service API.

=====================================

To find your Access Key and Secret Access Key:

    Log in to your AWS Management Console.
    Click on your user name at the top right of the page.
    Click on the Security Credentials link from the drop-down menu.
    Find the Access Credentials section, and copy the latest Access Key ID.
    Click on the Show link in the same row, and copy the Secret Access Key.

​=============================

IP address of docker machin
docker-machine ip myvm1 myvm2 (myvm1 and myvm2 are docker machine instances)

Docker command reference
https://docs.docker.com/engine/reference/commandline/container_ls/
https://tecadmin.net/remove-docker-images-and-containers/#

1. Starting jenkins
docker run -p 8080:8080 -p 50000:50000 jenkins

2. To login into jenkins container.
docker exec -it 3f3e5b4aedcb bash

3. Start the ZooKeeper container
docker run -d -p 2181:2181 -p 2888:2888 -p 3888:3888 garland/zookeeper

4. Start Mesos Master
docker run --net="host" -p 5050:5050 -e "MESOS_HOSTNAME=${HOST_IP}" -e "MESOS_IP=${HOST_IP}" -e "MESOS_ZK=zk://${HOST_IP}:2181/mesos" -e "MESOS_PORT=5050" -e "MESOS_LOG_DIR=/var/log/mesos" 
-e "MESOS_QUORUM=1" -e "MESOS_REGISTRY=in_memory" -e "MESOS_WORK_DIR=/var/lib/mesos" -d garland/mesosphere-docker-mesos-master

5. Start Mesos Slave in a container

docker run -d --name mesos_slave_1 --entrypoint="mesos-slave" -e "MESOS_MASTER=zk://${HOST_IP}:2181/mesos" -e "MESOS_LOG_DIR=/var/log/mesos" -e "MESOS_LOGGING_LEVEL=INFO" garland/mesosphere-docker-mesos-master:latest

6. Start Marathon
docker run -d -p 8080:8080 garland/mesosphere-docker-marathon --master zk://${HOST_IP}:2181/mesos --zk zk://${HOST_IP}:2181/marathon

The Mesos webpage will be at this address:
http://${HOST_IP}:5050


Continuous integration with Jenkins and disposable containers
https://stefanprodan.com/2016/continuous-integration-with-jenkins-and-disposable-containers/

===

Inspect 
You can inspect images with docker inspect <tag or id>.

pull sonar 
docker pull sonarqube

docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 sonarqube


run below command in the project and then check 
mvn sonar:sonar \
  -Dsonar.host.url=http://0.0.0.0:9000 \
  -Dsonar.login=6731a5f5de5a1dca6cac93e96ae428f26ed0a1e7

Configure sonar and jenkins 
https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Jenkins

Difference between docker swarm and compose
https://www.quora.com/Whats-the-difference-between-Docker-Swarm-Docker-Compose-and-Docker-Networks