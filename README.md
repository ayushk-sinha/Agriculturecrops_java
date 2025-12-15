# Agriculture Crop System (Backend)

This repository contains the backend implementation for an **Agriculture Crop Management System**. It is built using a microservices architecture with **Java** and the **Spring Boot** framework. The system provides core functionalities for managing crop data, farm conditions, and recommendations.

## 🚀 Technologies Used

The project leverages a modern tech stack to ensure scalability, resilience, and maintainability:

*   **Java**: The core programming language.
*   **Spring Boot**: The application framework for building standalone, production-ready applications.
*   **Spring Cloud Eureka**: Used for **Service Discovery**, allowing microservices to register themselves and discover others dynamically.
*   **Spring Cloud API Gateway**: Acts as the single entry point (edge service) for all client requests, handling routing, load balancing, and cross-cutting concerns like authentication.
*   **Spring Data JPA/Hibernate**: For data persistence and interaction with the database.
*   **Mockito/JUnit**: The primary framework for writing and running comprehensive unit and integration tests.
*   **Maven**: Dependency management and build automation tool.
*   **MySQL (or other DB)**: The database for storing application data.

## 💡 System Overview

The application is structured as a set of interconnected microservices, each focusing on a specific business domain, such as:

*   **Crop Service**: Manages information about different crops, suitable environmental conditions, and yield data.
*   **Farm Sensor Service**: Handles data ingestion from IoT devices or APIs related to soil moisture, weather, and climate conditions.
*   **Recommendation Service**: Processes data from the other services to provide data-driven suggestions for optimal planting, fertilization, and irrigation schedules.

## 🛠️ Getting Started

Follow these steps to set up and run the project on your local machine.

### Prerequisites

*   Java Development Kit (JDK) 17+
*   Maven
*   Git
*   A running instance of MySQL (or configure for H2 for simple local testing)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone github.com
    cd Agriculturecro
    ```

2.  **Configure Application Properties:**
    Navigate to the `src/main/resources/application.yml` (or `.properties`) file within each microservice module and configure your database connection details and Eureka server URL (`http://localhost:8761/eureka`).

### Running the Services

The services should be started in a specific order:

1.  **Start the Eureka Discovery Server:**
    Navigate to the `discovery-server` module and run the main application class. Ensure the server is running, typically on port `8761`.

2.  **Start the Individual Microservices:**
    Start the main application classes for `crop-service`, `farm-sensor-service`, and `recommendation-service`. They will register themselves with the Eureka server.

3.  **Start the API Gateway:**
    Finally, run the main application class for the `api-gateway` module. This service routes all requests to the correct backend services.

## 🧪 Testing

Unit and integration tests are crucial for microservices reliability. We use **Mockito** to mock dependencies and isolate components during unit testing.

To run tests for a specific module (e.g., `crop-service`), navigate to its directory and execute:

```bash
mvn test
