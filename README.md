# Timesheet Clock API

![badge0](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white) ![badge1](https://img.shields.io/badge/Spring_Boot-3-6db33f?logo=springboot&logoColor=white) ![badge2](https://img.shields.io/badge/Maven-3.9-c71a36?logo=apachemaven&logoColor=white)

## Overview
A lightweight Java-based timesheet tracking API designed for managing worker clock-in/clock-out events with support for project tracking.

## Features
- Record clock-in/clock-out events
- List and delete timesheet entries
- In-memory data persistence

## Tech Stack
- Java 21
- Spring Boot 3.4
- Maven

## Getting Started
### Prerequisites
- JDK 21
- Maven 3.9+

### Installation
1. Clone the repository
2. Run `./mvnw spring-boot:run`

## API Reference
| Method | Path | Description |
| :--- | :--- | :--- |
| GET | /api/timesheets | List all entries |
| POST | /api/timesheets | Create new entry |
| DELETE | /api/timesheets/{id} | Delete an entry |

## Project Structure
```
src/main/java/dev/edx0n/timesheetclockapi/
├── controller/
├── dto/
├── model/
├── service/
└── store/
```

## Available Scripts
- `./mvnw spring-boot:run` - Start the application

## License
MIT

## Author
Built by [@Edx0n](https://github.com/Edx0n)