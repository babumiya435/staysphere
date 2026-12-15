Architecture knowledge test
5 questions

Q1. Why do we keep apps/web and apps/admin separate instead of building one React application?

Because React doesn't support multiple user roles

Because they have different deployment, authorization and user-experience requirements

Because each needs a separate database

Correct

Separate applications allow independent release and security boundaries while sharing reusable UI packages.



Q2. Why should the Booking Service own its PostgreSQL schema?

To prevent other services from directly coupling to its data and business rules

To make all services use the same database credentials

To avoid using REST APIs

Correct

Database ownership protects service autonomy and prevents hidden dependencies.



Q3. What is the primary responsibility of the GraphQL Router?

Store all hotel and booking data

Replace all backend microservices

Compose and route requests across federated subgraphs

Correct

The router composes the supergraph and coordinates query execution across subgraphs.



Q4. Where should Kubernetes deployment manifests live?

services/booking/src

infrastructure/kubernetes

packages/common

Correct

Infrastructure configuration should remain separate from business logic.



Q5. Why use RabbitMQ for booking notifications?

To make all booking operations synchronous

To decouple event producers from asynchronous consumers

To replace PostgreSQL transactions

Correct

Messaging decouples notification processing from the booking request lifecycle.


5/5