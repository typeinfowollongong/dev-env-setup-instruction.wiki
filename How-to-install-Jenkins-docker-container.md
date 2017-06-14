download Jenkins docker image from 
https://hub.docker.com/r/jenkinsci/jenkins/


instructions from 
https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+with+Docker

create Jenkins home folder $PWD/jenkins

$ docker run -it -p 48082:8080 -v $PWD/jenkins:/var/jenkins_home:z -t jenkinsci/jenkins:lts

$ docker start [container id]