## Service Discovery

### Build and Run
```shell
chmod +x ./mvnw
./mvnw install
java -jar target/service-discovery-app-0.0.1-SNAPSHOT.jar \
  --spring.profiles.active=dev
```
### Running in Docker
Build the image
docker build -t service-discovery .

### Run the container

docker run \
-p 8761:8761 \
-e SPRING_PROFILES_ACTIVE=docker \
service-discovery