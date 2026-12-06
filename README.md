# Bank Discovery Server

Standalone Eureka registry for the banking services. Run with `mvn spring-boot:run` or build with `mvn clean verify`.

The Eureka dashboard is available at [http://localhost:8761](http://localhost:8761). The port can be changed with `DISCOVERY_SERVER_PORT`.

Clients should register using `http://localhost:8761/eureka/` and publish their service names and reachable addresses.
