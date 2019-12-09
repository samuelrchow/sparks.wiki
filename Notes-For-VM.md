Docker Jenkins command:
```
docker run \
  -u root \
  --rm \
  -d \
  -p 8082:8080 \
  -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkinsci/blueocean
```
Jenkins用户名密码：demo/demo

Docker Nexus command:
```
```
Nexus用户名密码：demo/demo