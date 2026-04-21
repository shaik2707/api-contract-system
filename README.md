📐 Cross-Team API Contract System
> Independently architected external-facing REST APIs and OpenAPI/Swagger contracts adopted across 3 cross-functional teams.
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat&logo=openapiinitiative&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
---
Overview
As the sole owner of the external API layer for Project Aurora, I designed and documented a suite of REST APIs that served as the primary bridge between device firmware, developer tooling, and the platform's distributed backend. The contracts I authored were adopted across 3 cross-functional teams and became the integration standard for the entire platform.
---
The Problem
Multiple teams — firmware engineers, platform developers, and frontend consumers — were building against undocumented, inconsistently structured APIs. This caused integration delays, breaking changes, and duplicated effort across teams. There was no single source of truth for how services communicated.
---
My Approach
Designed a RESTful API architecture with clean resource modeling, consistent error schemas, and versioning strategy
Authored OpenAPI/Swagger contracts as the authoritative source of truth, enabling auto-generated client SDKs and documentation
Added GraphQL endpoints for flexible frontend querying, reducing over-fetching for UI consumers
Ran API design reviews with each consuming team to validate contracts before implementation
Enforced security standards including OAuth2 token validation, rate limiting, and input schema enforcement
---
API Design Principles
```yaml
# Example: Device State Endpoint Contract (OpenAPI 3.0)
/devices/{deviceId}/state:
  get:
    summary: Get current device state
    security:
      - bearerAuth: []
    parameters:
      - name: deviceId
        in: path
        required: true
        schema:
          type: string
    responses:
      '200':
        description: Device state retrieved successfully
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DeviceState'
      '404':
        description: Device not found
      '401':
        description: Unauthorized
```
---
Key Results
Metric	Result
Teams adopting contracts	3 cross-functional teams
Integration timeline reduction	Significant acceleration
API endpoints documented	Full platform surface area
Breaking changes post-launch	0 (versioning strategy)
---
Tech Stack
Layer	Technology
API Design	OpenAPI 3.0, Swagger UI
Backend	Python FastAPI, GraphQL
Auth	OAuth2, Bearer Tokens
Frontend Consumers	JavaScript, TypeScript
Documentation	Swagger UI, Redoc
---
Lessons Learned
Contract-first API design (writing the OpenAPI spec before implementation) saved weeks of rework
GraphQL and REST serve different consumer needs — offering both gave teams flexibility without overhead
Security cannot be bolted on — designing auth, rate limiting, and input validation into the contract from day one prevented vulnerabilities downstream
---
Contact
Fazal Shaik · LinkedIn · fazal.shaik2025@gmail.com
