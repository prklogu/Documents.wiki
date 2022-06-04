https://springframework.guru/eureka-service-registry/

# Eureka Server:

## Dependency:
- org.springboot.boot

spring-boot-starter-web

- org.springboot.cloud

spring-cloud-starter-netflix-eureka-server

## Annotation:
@EnableEurekaServer

@SpringBootApplication

## application.properties
server.port=8761

eureka.client.register-with-eruka=false

erueka.client.fetch-registery=false