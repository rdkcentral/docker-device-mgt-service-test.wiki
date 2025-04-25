### 1. Pull Container:
docker pull [ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:1.6.5](http://ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:1.6.5)
### 2. View pulled Images:
docker image ls
### 3. Run Native Platform and mockxconf:
docker run --name=docker-native-platform -d [ghcr.io/docker-device-mgt-service-test/native-platform](http://ghcr.io/docker-device-mgt-service-test/native-platform)

docker run --name=docker-mockxconf -d ghcr.io/docker-device-mgt-service-test/mockxconf
### 4. Enter Native container:
docker exec -it docker-native-platform bash

docker exec -it docker-mockxconf bash