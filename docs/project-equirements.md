Building a Hotel booking web application from scratch:
which includes
1.Guest Portal
2.Hotel management
3.platform administrator
4.analytics

Tech stack used: (My Answer) - Vague - 5/7
FE - Reactjs - 0
BE - nodejs - 0
DB - postgres + mongodb - 1
package manager - pnpm - 1
ci/cd - github actions - 1
containarisation - docker + docker compose - 1
claude - AWS - 1

Tech stack used: (My Answer) - Perfect
FE - React + Typescript -> Guest + Admin web Portals
State - TanStack Query(Server) + Zustand(Client) -> Server and Client State
BE - Nodejs + Typescript + NestJS -> Business Services
API - REST + GraphQL -> External APIs and Unified Graph
Database - PostgreSQL -> Hotels, Rooms, Reservations
No SQL - MongoDB -> Audit/Event Documents
Cache - Redis -> Availability cache, rate limits
Messaging - RabbitMQ -> Asynchronous booking events
Containers - Docker + Docker Compose -> Local infrastructure
Orchestration - Kubernetes -> Deployment and Scaling
Cloud - AWS -> Deployment and managed services
CI/CD - Github Actions -> Build + Test + Deploy
Testing - Jest + Supertest + Playwright -> Unit testing , integration, e2e
Observability - OpenTelemetry + structured logs -> Tracing and monitoring


Architecture Planned:
![alt text](<Screenshot 2026-12-08 at 7.46.56 PM.png>)




