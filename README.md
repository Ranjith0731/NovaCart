# NovaCart
NovaCart is a FAANG-level e-commerce system designed with Spring Boot, Java, and modern frontend integration, built to demonstrate real-world scalability, reliability, and design excellence — from microservice architecture and event-driven systems to caching, database sharding, and distributed design.

🏛️ Architectural OverviewThis project is built upon a Modular Layered Architecture to ensure a clean separation of concerns, high cohesion, low coupling, and maintainability.Controller Layer: Exposes the RESTful API endpoints and handles incoming HTTP requests. It is responsible for request validation and delegating business logic to the service layer.Service Layer: Contains the core business logic. It orchestrates operations, handles transactions, and coordinates with other modules, often via asynchronous events.Repository Layer (Data Access): Manages all database interactions using Spring Data JPA (for MySQL) and Spring Data MongoDB (for the product catalog), abstracting the underlying data sources.Event-Driven Core: Uses Apache Kafka as a message broker for asynchronous communication between modules (e.g., Order places event, Payment processes, Notification sends email).Security: Handled by Spring Security, with JWTs (JSON Web Tokens) used for stateless, secure authentication and authorization on protected endpoints.

✨ Key FeaturesSecure User Management: JWT-based authentication (Login/Register) with role-based access control (USER, ADMIN).Full Product Catalog: Complete CRUD operations for products and categories, leveraging MongoDB for a flexible and scalable product schema.High-Performance Cart: A persistent, user-specific cart backed by Redis for high-speed read/write operations.Complete Order Lifecycle: Full order management from PENDING to DELIVERED, including order placement and history tracking.Event-Driven Architecture: Decoupled modules using Kafka. A placed order publishes an event, which is consumed by Payment and Notification services asynchronously.Polyglot Persistence: Uses the right database for the job: MySQL for transactional data (Users, Orders) and MongoDB for catalog data (Products).Asynchronous Notifications: Kafka consumers listen for events (e.g., ORDER_CONFIRMED) to trigger mock email/SMS notifications.Centralized Exception Handling: Provides consistent, meaningful error responses across the API.API Documentation with Swagger/OpenAPI: Integrated Swagger UI for interactive API documentation and easy testing.

🛠️ Technology StackCategoryTechnologyFrameworkSpring Boot 3.xSecuritySpring Security 6.x, JSON Web Tokens (JWT)DatabaseSpring Data JPA, Hibernate, MySQL 8.x, Spring Data MongoDBCachingSpring Data Redis, RedisMessagingSpring Kafka, Apache KafkaAPI & DocumentationSpring Web (REST Controllers), SpringDoc OpenAPI (Swagger UI)Build ToolApache MavenUtilitiesLombok, ModelMapper

🚀 Environment Setup & InstallationFollow these instructions to get the backend service running on your local machine for development and testing.PrerequisitesJava JDK 17 or newerApache Maven 3.8+Docker and Docker Compose (Required for databases and Kafka)

1. Clone the RepositoryBashgit clone https://github.com/your-username/NovaCart.git
cd NovaCart
2. Infrastructure Setup (Docker Compose)This project requires MySQL, MongoDB, Redis, and Kafka. The easiest way to run them is with Docker Compose. Create a docker-compose.yml file in the root directory:YAMLversion: '3.8'
services:
  mysql-db:
    image: mysql:8.0
    container_name: novacart-mysql
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=12345
      - MYSQL_DATABASE=novacart
  
  mongo-db:
    image: mongo:latest
    container_name: novacart-mongo
    ports:
      - "27017:27017"
    
  redis-cache:
    image: redis:latest
    container_name: novacart-redis
    ports:
      - "6379:6379"

  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    container_name: zookeeper
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181

  kafka-broker:
    image: confluentinc/cp-kafka:latest
    container_name: kafka
    ports:
      - "9092:9092"
    depends_on:
      - zookeeper
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: 'zookeeper:2181'
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
Run Docker Compose to start all services:Bashdocker-compose up -d
3. Application ConfigurationNavigate to the configuration file at src/main/resources/application.properties.Ensure the properties match the services running in Docker. The port is set to 8085.Properties# --------------------------------------------------
# SERVER CONFIGURATION
# --------------------------------------------------
server.port=8085

# --------------------------------------------------
# DATABASE CONFIGURATION (MySQL)
# --------------------------------------------------
spring.datasource.url=jdbc:mysql://localhost:3306/novacart?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=12345
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# --------------------------------------------------
# MONGODB CONFIGURATION (Product Catalog)
# --------------------------------------------------
spring.data.mongodb.uri=mongodb://localhost:27017/novacart_catalog

# --------------------------------------------------
# REDIS CACHE CONFIGURATION (Cart)
# --------------------------------------------------
spring.redis.host=localhost
spring.redis.port=6379

# --------------------------------------------------
# KAFKA CONFIGURATION (Events)
# --------------------------------------------------
spring.kafka.bootstrap-servers=localhost:9092

# --------------------------------------------------
# JWT SECURITY
# --------------------------------------------------
jwt.secret.key=YourVeryStrongAndLongSecretKeyForJWTs-ChangeThis
4. Build and Run the ApplicationYou can run the application using Maven or directly from your IDE.Using Maven:Bash# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
Using an IDE (IntelliJ, Eclipse):Import the project as a Maven project.Locate the main application class NovaCartApplication.java and run it.The application will start on http://localhost:8085.📄 API Documentation & UsageThis project uses SpringDoc OpenAPI to generate live API documentation. Once the application is running, you can access the interactive Swagger UI to view all endpoints, see their models, and execute test requests directly from your browser.Swagger UI URL: http://localhost:8085/swagger-ui.html<details><summary><strong>Click to expand API Endpoint Summary</strong></summary>HTTP MethodEndpointDescriptionAccessPOST/api/auth/registerRegister a new user.PublicPOST/api/auth/loginAuthenticate a user and get a JWT.PublicGET/api/users/profileGet the authenticated user's profile.Authenticated UserGET/api/productsGet all products (with search/filter).PublicGET/api/products/{id}Get a single product by its ID.PublicPOST/api/admin/productsCreate a new product.AdminPUT/api/admin/products/{id}Update an existing product.AdminGET/api/cartGet the current user's cart.Authenticated UserPOST/api/cart/addAdd an item to the cart.Authenticated UserDELETE/api/cart/item/{productId}Remove an item from the cart.Authenticated UserPOST/api/orders/placePlace a new order from the cart.Authenticated UserGET/api/ordersGet the current user's order history.Authenticated UserGET/api/orders/{id}Get details for a specific order.Authenticated User</details>📁 Project StructureThe project follows a package-by-feature (or modular) structure to enhance modularity and prepare for a potential microservice decomposition..

└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── novacart
    │   │           ├── NovaCartApplication.java # Main entry point
    │   │           │
    │   │           ├── common                   # Shared components (DTOs, Utils)
    │   │           ├── config                   # Global Spring configs (Security, Kafka, Redis)
    │   │           ├── exception                # Global exception handling
    │   │           │
    │   │           ├── user                     # --- USER MODULE ---
    │   │           │   ├── controller
    │   │           │   ├── dto
    │   │           │   ├── entity
    │   │           │   ├── repository
    │   │           │   └── service
    │   │           │       ├── UserService.java (Interface)
    │   │           │       └── impl
    │   │           │
    │   │           ├── product                  # --- PRODUCT MODULE ---
    │   │           │   ├── controller
    │   │           │   ├── dto
    │   │           │   ├── entity               # (MongoDB Document)
    │   │           │   ├── repository           # (MongoRepository)
    │   │           │   └── service
    │   │           │
    │   │           ├── cart                     # --- CART MODULE ---
    │   │           │   ├── controller
    │   │           │   ├── model                # (Redis Model)
    │   Details:           │   ├── repository           # (Redis Repository)
    │   │           │   └── service
    │   │           │
    │   │           ├── order                    # --- ORDER MODULE ---
    │   │           │   ├── controller
    │   │           │   ├── dto
    │   │           │   ├── entity
    │   │           │   ├── repository
    │   │           │   └── service
    │   │           │
    │   │           ├── payment                  # --- PAYMENT MODULE ---
    │   │           │   ├── controller
    │   │           │   ├── publisher            # (Kafka Producer)
    │   │           │   └── service
    │   │           │
    │   │           └── notification             # --- NOTIFICATION MODULE ---
    │   │               ├── listener             # (Kafka Consumer)
    │   │               └── service
    │   │
    │   └── resources
    │       ├── application.properties           # Main config file
    │       └── static/
    │
    └── test
        └── java
            └── com
                └── novacart                   # Unit & Integration Tests
👨‍💻GitHub: https://github.com/Ranjith0731/NovaCart
LinkedIn: https://www.linkedin.com/in/ranjithkumar36
