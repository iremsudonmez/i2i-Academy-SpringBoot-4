# i2i Academy - Spring Boot Assignment

A simple RESTful web service built with Spring Boot, demonstrating
the fundamentals of bootstrapping a Java web application and deploying
it to a cloud virtual machine.

## Tech Stack
- Java 25 (Amazon Corretto / Eclipse Temurin)
- Spring Boot 3.x (Spring Web)
- Maven

## What it does
Exposes a single REST endpoint at the root path (`/`) that returns
a plain-text welcome message.

## How to run locally
./mvnw spring-boot:run
Then open `http://localhost:8080` in your browser.

## Cloud Deployment
The same application is deployed on an AWS EC2 instance
(Amazon Linux 2023) and served on port 8080.