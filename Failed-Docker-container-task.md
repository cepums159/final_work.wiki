Izpildot uzdevumu pēc nosacījumiem, nevar piekļūt lapai. 

- ### Solis 1: Izveido EC2 serverī Dockerfile

``` ubuntu@ip-172-31-25-177:~/renate$ touch Dockerfile
ubuntu@ip-172-31-25-177:~/renate$ sudo nano Dockerfile
ubuntu@ip-172-31-25-177:~/renate$ cat Dockerfile
FROM openjdk:18-jdk-alpine3.14
  ENV PETCLINIC_VERSION=5.3.0
  RUN apk update && \
      apk add tar \
              wget
  RUN wget -O petclinic.tar.gz "https://github.com/spring-petclinic/spring-framework-petclinic/archive/refs/tags/v${PETCLINIC_VERSION}.tar.gz" -q \
      && tar -xzf petclinic.tar.gz \
      && rm -f petclinic.tar.gz
  RUN apk del tar \
              wget

  EXPOSE 8080
  WORKDIR spring-framework-petclinic-${PETCLINIC_VERSION}
  ENTRYPOINT ["./mvnw", "jetty:run-war"]
```

- ### Solis 2: Izveido Docker image no izveidotā faila. 

``` 
ubuntu@ip-172-31-25-177:~/renate$ sudo docker build -t petclinic-image:5.3.0 . 
```

- ### Solis 3: Pārbauda, ka image ir izveidots

```
ubuntu@ip-172-31-25-177:~/renate$ sudo docker images
REPOSITORY                                   TAG       IMAGE ID       CREATED             SIZE
petclinic-image                              5.3.0     8ed98b3d6152   9 seconds ago       335MB
```

- ### Solis 4: Izveido docker konteineri ar šo image

```
ubuntu@ip-172-31-25-177:~/renate$ sudo docker run -p 7020:7020 -d petclinic-image:5.3.0
df30b44068a4da7d71587b03cd49a2de0e4dee54daeae415728d7fbc3e2fd244 
```

- ### Solis 5: Pārbauda ka konteineris ir izveidots 

``` 
ubuntu@ip-172-31-25-177:~/renate$ sudo docker ps
CONTAINER ID   IMAGE                                        COMMAND                  CREATED         STATUS         PORTS                                                 NAMES
df30b44068a4   petclinic-image:5.3.0                        "./mvnw jetty:run-war"   7 seconds ago   Up 6 seconds   0.0.0.0:7020->7020/tcp, :::7020->7020/tcp, 8080/tcp   gracious_driscoll
```

- ### Solis 6: Atver http://54.201.114.163:7020/

![image](https://github.com/cepums159/final_work/assets/30258260/37cc6d06-42e5-46cf-81a7-f842b3983bfa)

- ### Solis 7: Pārbauda EC2 instances inbound un outbound security grupas rules, ka porti ir atļauti: 

![image](https://github.com/cepums159/final_work/assets/30258260/a6a71a0c-2a67-4a77-88d2-47c6156be52f)


- ### Solis 8: Nākt klajā ar jaunu plānu. 