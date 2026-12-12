# Topic Name

## Learn

**Service Discovery**
		Microservices architecture breaks a large application into smaller, independent services that communicate with each other. As the number of services grows, managing communication between them becomes complex. Service Discovery and Service Registry solve this problem by dynamically locating services.

- Helps services find and communicate with each other
- Eliminates the need to manually manage IP addresses and ports
- Essential for scalable and distributed systems

**API Gateway**
		An API Gateway is a single entry point that receives client requests and forwards them to appropriate backend services. It simplifies client-server communication and provides centralized control over API traffic.

- Provides a unified interface for accessing backend APIs.
- Supports authentication, rate limiting, logging, and request transformation.

**Circuit Breaker** 
		The Circuit Breaker pattern is like a safety switch for microservices. Suppose your online store depends on a payment service. If that service starts failing repeatedly, the circuit breaker “trips” and stops further calls for a while, preventing cascades and giving the service time to recover. 
		[Circuit Breaker Pattern](https://www.geeksforgeeks.org/advance-java/introduction-to-microservice-circuit-breakers-in-spring-boot/) prevents cascading failures in microservices by halting calls to failing services after a threshold is reached and providing graceful fallbacks. Resilience4J is a lightweight Java library that implements resilience patterns like Circuit Breaker, Retry, Rate Limiter, and Bulkhead to build fault-tolerant applications.
		let's understand circuit breaker pattern with this example:

- Your store makes a request to the payment service to process a payment. Everything works fine.
- Suddenly, the payment service has issues and fails three times in a row.
- The circuit breaker trips and enters an "open" state. Now, when your store tries to contact the payment service, it immediately gets an error response instead of trying to connect again.
- After a set time, the circuit breaker changes to a "half-open" state. It allows a few test requests to see if the payment service is back online.
- If those requests succeed, the circuit breaker resets to "closed," and everything goes back to normal. If they fail, it stays open longer, giving the payment service more time to recover.

**Event-Driven Architecture**
		Event-Driven Architecture (EDA) is a software design approach in which application components communicate by producing and reacting to events that represent significant actions or state changes.

- Supports asynchronous and near-real-time processing.
- Reduces direct dependencies between application components.
- Uses messaging infrastructure such as brokers, queues, topics, and event streams for event delivery.

**Saga Pattern**
		Saga Pattern is used to maintain data consistency across microservices.
		Each service executes a local transaction and publishes an event. 
		If a later step fails, compensating transactions undo previously completed work. 
		There are two variants: Choreography, where services communicate via events, and Orchestration, where a central coordinator controls the flow. 
		A typical e-commerce saga is Order → Inventory → Payment → Shipping, with compensations 
		such as Refund Payment, Release Inventory, and Cancel Order when a step fails.

**CQRS Pattern**
		CQRS separates Write Operations (Commands) from Read Operations (Queries).
		
Retry Pattern

Circuit Breaker Pattern
	

References
[Event-Driven Architecture (EDA) - GeeksforGeeks](https://www.geeksforgeeks.org/system-design/event-driven-architecture-system-design/)
[Spring Boot - Circuit Breaker Pattern with Resilience4J - GeeksforGeeks](https://www.geeksforgeeks.org/advance-java/spring-boot-circuit-breaker-pattern-with-resilience4j/)
[CQRS Design Pattern in Microservices - GeeksforGeeks](https://www.geeksforgeeks.org/system-design/cqrs-design-pattern-in-microservices/)
[Service Discovery and Service Registry in Microservices - GeeksforGeeks](https://www.geeksforgeeks.org/java/service-discovery-and-service-registry-in-microservices/)
[Circuit Breaker Pattern in Microservices - GeeksforGeeks](https://www.geeksforgeeks.org/system-design/what-is-circuit-breaker-pattern-in-microservices/)
## Interview

### 1. What is a microservice?

A microservice is a small, independently deployable unit that focuses on doing one thing well, often aligned to a specific business feature.

In practice, this means:

- It owns its own logic and data store.
- It can be developed, deployed, and scaled independently.
- It communicates with other services via lightweight protocols, such as HTTP/REST or messaging.

It’s the opposite of a monolith, where everything is combined into one huge application, and changing a single line of code requires retesting the entire app.

### 2. How is a monolith different from microservices?

In a monolith, everything is bundled into a single, extensive application that's deployed as a single entity, comprising the UI, business logic, and database access. A bug in the billing module can disrupt your user login. 

In a microservices architecture, each function (such as billing, authentication, or search) resides in its own service. That isolation brings flexibility but also complexity. 

But if you’ve ever waited forever just for a monolithic application to build after you fixed a single line of code, you’ll love microservices.



## Revision

One-line summary.