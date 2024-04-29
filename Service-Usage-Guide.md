This guide is designed to provide detailed insights into the usage of each service within the project, focusing specifically on their interactions and their default setups.
# Overall architecture
SaleSync adopts a microservices architecture, enhancing scalability and adaptability. Below is the brief explanation of each and every part of the system.
- `api-gateway`: serves as the entry point for  communicating between end users and backend services.
- `authentication` service: ensures secure access to create/manage users within each companies through **KeyCloak**.
- `type-service`: provides customizable metadata structures for customizable objects within each tenant.
- `record-service`: stores corresponding data.
- notification-service`: provides a asynchronous way to send notifications from a service to clients.
- `service-registry`: enables seamless service discovery between different instances of `type-service` and `record-service`.
- We use **RabbitMQ** as an asynchronous interaction server between services.

The web application communicates with and only with the `api-gateway` service to enable user interaction via the client interface.
This architecture empowers businesses with flexibility, scalability, and efficient data management capabilities.
# Development additional information
| Service/Server     | Technology         | Default Port |
|--------------------|--------------------|--------------|
| `api-gateway`      | Java Spring Boot   |     8083     |
| `authentication`   | Java Spring Boot   |     8083     |
| `type-service`     | Java Spring Boot   |     5000     |
| `record-service`   | Java Spring Boot   |     8292     |
| `service-registry` | Java Spring Boot   |     8761     |
| `frontend`         | React + TypeScript |     5173     |
