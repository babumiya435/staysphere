A. .git/ — Version control engine
    Directory	Purpose
    hooks/	Scripts triggered by Git events
    info/	Repository-specific information and exclusions
    objects/	Stores Git objects: commits, trees and file contents
    refs/	References to branches and tags
    refs/heads/	Local branch references

B. .github/workflows/ — CI/CD automation
.github/
└── workflows/
    ├── ci.yml
    ├── test.yml
    ├── build.yml
    └── deploy.yml

C. apps/ — User-facing applications
apps/
├── web/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
└── admin/
    ├── src/
    ├── public/
    ├── package.json
    └── vite.config.ts
    web/ – Guest application

The customer uses it to:
- Search hotels.
- View room details.
- Check availability.
- Make bookings.
- Cancel bookings.
- View booking history.
admin/ – Hotel management application

Hotel employees use it to:
- Manage hotels.
- Add rooms.
- Update prices.
- Manage inventory.
- Process check-ins and check-outs.
- Monitor reservations.

D. services/ — Backend business capabilities
services/
├── identity/
├── hotel/
├── booking/
├── payment/
└── notification/
Service	Business responsibility
Identity	Users, authentication, authorization
Hotel	Hotels, rooms, room types, pricing
Booking	Reservations, availability, cancellation
Payment	Payment processing and status
Notification	Booking confirmation, cancellation messages


E. packages/ — Shared technical libraries
packages/
├── contracts/
├── common/
├── config/
└── ui/
Package	What it contains	Example
contracts	Shared API types and schemas	Booking DTOs
common	Technical utilities	Logger, error types
config	Shared configuration	TypeScript, ESLint
ui	Shared React components	Buttons, forms, modals

F. gateway/graphql-router/ — GraphQL Federation entry point
gateway/
└── graphql-router/
    ├── src/
    ├── config/
    ├── supergraph/
    ├── package.json
    └── Dockerfile
                 GraphQL Router
                   |
             Supergraph
                   |
          +--------+--------+
          |        |        |
        Hotel    Booking  Identity
       Subgraph  Subgraph  Subgraph

G. database/ — Database infrastructure and definitions
PostgreSQL
│
├── identity
│   ├── users
│   └── roles
│
├── hotel
│   ├── hotels
│   ├── rooms
│   └── room_types
│
└── booking
    ├── reservations
    ├── reservation_items
    └── inventory
Why PostgreSQL?

Consider two customers booking the last available room.

We need:
- ACID transactions.
- Row-level locking or atomic conditional updates.
- Constraints.
- Referential integrity.
- Consistent inventory management.
PostgreSQL is well suited to this.

{
  "event": "BOOKING_CONFIRMED",
  "bookingId": "BKG1001",
  "userId": "USR1001",
  "hotelId": "HTL1001",
  "timestamp": "2026-12-09T10:00:00Z",
  "metadata": {
    "paymentStatus": "SUCCESS",
    "source": "WEB"
  }
}
Why MongoDB?
- Flexible event metadata.
- Document-oriented storage.
- Convenient audit and operational records.
Important: MongoDB is not our source of truth for room inventory or bookings. PostgreSQL is.

H. infrastructure/ — Deployment and operations
docker/
├── postgres/
├── redis/
├── mongodb/
└── rabbitmq/
Docker allows us to package applications and dependencies into reproducible environments.

kubernetes/
├── namespaces/
├── deployments/
├── services/
├── ingress/
├── configmaps/
├── secrets/
└── autoscaling/
We can run multiple Booking Service replicas:
             Kubernetes
                  |
            Booking Service
             /    |    \
           Pod   Pod   Pod

aws/
Contains cloud infrastructure configuration.

We'll eventually use infrastructure as code, preferably Terraform:
aws/
├── modules/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── production/
└── main.tf
Potential AWS services:
AWS service	Purpose
EKS	Kubernetes
RDS	PostgreSQL
ElastiCache	Redis
S3	Static assets
ECR	Container images
CloudWatch	Logs and monitoring
ALB	Application traffic routing
IAM	Permissions and identities

I. Docs/ — Engineering documentation

api/
Contains API specifications.

Examples:
- OpenAPI specifications.
- GraphQL schemas.
- API contracts.
- Request and response examples.


package.json
This is the root Node.js project manifest.

It describes the project and defines root-level scripts and development tools.
The root package should coordinate the workspace, not contain all application dependencies.

pnpm-workspace.yaml
This file tells pnpm which directories contain workspace packages.
packages:
  - "apps/*"
  - "services/*"
  - "packages/*"
  - "gateway/*"
  Why use pnpm instead of npm workspaces?
- Efficient dependency storage.
- Workspace protocol.
- Strict dependency resolution.
- Monorepo management.
- Faster installations in many large-workspace scenarios.
