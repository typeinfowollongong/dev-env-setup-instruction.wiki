Intruction:
https://hub.docker.com/r/sonatype/nexus/

1. open docker command line
1. $ docker pull sonatype/nexus (download nexus docker image)
1. $ docker run -d -p 8081:8081 --name nexus sonatype/nexus:oss (run nexus)

http://localhost:8081/nexus/
default user/password: admin/admin123