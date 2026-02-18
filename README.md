# Git Local Config Repository

A centralized configuration repository for managing environment-specific properties in a Spring Cloud microservices architecture.

## Overview

This repository serves as a Git-based configuration store for the **Limits Service** microservice within the Spring Cloud microservices ecosystem. It uses Spring Cloud Config Server to manage and distribute configuration properties across different deployment environments.

## Repository Structure

```
git-localconfig-repo/
├── limits-service.properties      # Default/production configuration
├── limits-service-dev.properties  # Development environment configuration
├── limits-service-qa.properties   # QA environment configuration
└── README.md
```

## Configuration Files

### `limits-service.properties`
Default production configuration for the Limits Service.
- **limits-service.minimum**: 4
- **limits-service.maximum**: 996

### `limits-service-dev.properties`
Development environment configuration with higher limits for testing.
- **limits-service.minimum**: 8
- **limits-service.maximum**: 1888

### `limits-service-qa.properties`
QA environment configuration for testing with intermediate limits.
- **limits-service.minimum**: 7
- **limits-service.maximum**: 1777

## Usage

This repository is used in conjunction with **Spring Cloud Config Server**. The Config Server clones this repository and serves configuration properties to client microservices.

### Setting Up

1. Clone this repository on your Config Server machine or configure your Config Server application properties to point to this repository URL
2. Configure your Limits Service microservices to fetch properties from the Config Server

### Property Naming Convention

Properties follow the format: `limits-service.<property-name>`

- **minimum**: Minimum threshold for the limits service
- **maximum**: Maximum threshold for the limits service

### Environment-Specific Configuration

The config server automatically selects the appropriate configuration file based on the active Spring profile:
- Active profile `prod` or default → uses `limits-service.properties`
- Active profile `dev` → uses `limits-service-dev.properties`
- Active profile `qa` → uses `limits-service-qa.properties`

## Integration with Spring Cloud Config

To integrate with Spring Cloud Config Server, ensure your client application has the following dependencies and configuration:

**Client Application (pom.xml)**
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```

**Client Application (bootstrap.properties)**
```properties
spring.cloud.config.uri=http://localhost:8888
spring.cloud.config.name=limits-service
spring.application.name=limits-service
```

## Contributing

When adding new properties:
1. Update all three environment files with appropriate values for each environment
2. Follow the existing naming convention: `limits-service.*`
3. Commit changes with clear messages
4. The Config Server will pull changes automatically (or on restart)

## License

Specify your license here (e.g., MIT, Apache 2.0)
