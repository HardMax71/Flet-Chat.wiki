The Flet-Chat application follows a clean architecture approach, separating concerns into distinct layers and utilizing various design patterns to ensure maintainability, testability, and scalability.

## Architecture Overview

The system is divided into several key components:

1. API Layer: Handles HTTP requests and responses
2. Interactors: Implements use cases and business logic
3. Gateways: Provides an abstraction over data access
4. Infrastructure: Manages external concerns like databases and caching
5. Domain: Contains core business entities and events

## Design Patterns and Components

### Unit of Work (UoW)

The Unit of Work pattern is implemented to manage database transactions and track changes to domain objects.

<details>
<summary>Click to view/hide UoW class diagram</summary>
<div>

![image](https://github.com/user-attachments/assets/9c217987-e4a1-4d2d-afe2-dc0c8404a55b)

</div>
</details>

### Data Mappers

Data Mappers are used to separate the in-memory representation of domain objects from their database representation.

### Gateways

Gateways provide an abstraction layer over data access, implementing repository-like interfaces for each domain entity.

### Interactors

Interactors (or Use Case classes) encapsulate and implement business rules, coordinating between gateways and domain objects.

### Event Dispatcher

An Event Dispatcher is used to handle domain events, allowing for loose coupling between components.

<details>
<summary>Click to view/hide Event Dispatcher class diagram</summary>
<div>

![image](https://github.com/user-attachments/assets/c12bef38-715e-4279-ae7f-664d65d74907)

</div>
</details>

### Security Service

A SecurityService class handles authentication and authorization concerns, including password hashing and JWT token management.

## Data Flow

1. HTTP requests are received by the API layer
2. The API layer uses Interactors to handle the request
3. Interactors use Gateways to access data
4. Gateways use the Unit of Work and Data Mappers to interact with the database
5. Domain events are dispatched using the Event Dispatcher
6. The API layer returns the response to the client

<details>
<summary>Click to view/hide Data Flow sequence diagram</summary>
<div>

![image](https://github.com/user-attachments/assets/a55c9873-c925-4972-bd22-db4714ab7a94)

</div>
</details>

## Key Components

- API Layer: Implemented using FastAPI, handling HTTP requests and responses.
- Interactors: Implement use cases such as user management, chat operations, and messaging.
- Gateways: Provide interfaces for data access, implemented for users, chats, messages, and tokens.
- Unit of Work: Manages database transactions and tracks changes to domain objects.
- Data Mappers: Handle the mapping between domain objects and database models.
- Event Dispatcher: Manages domain events, allowing for decoupled communication between components.
- Security Service: Handles authentication, authorization, and token management.
- Redis Client: Manages real-time communication and caching.

This architecture promotes separation of concerns, making the system more maintainable and testable. It also allows for easy extension and modification of individual components without affecting the entire system.







