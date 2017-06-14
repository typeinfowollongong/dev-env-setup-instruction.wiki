Intruction:
https://hub.docker.com/r/sonatype/nexus/

1. open docker command line
1. $ docker pull sonatype/nexus (download nexus docker image)
1. $ docker run -d -p 8081:8081 --name nexus sonatype/nexus:oss (create and run nexus container at the first time)
1. $ docker stop nexus (stop nexus container)
1. $ docker start nexus (start nexus container)
1. $ docker rm nexus (delete existing nexus container)

http://localhost:8081/nexus/
default user/password: admin/admin123