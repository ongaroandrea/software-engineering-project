# EZElectronics

**A full-stack web application for running an electronics store: product inventory, customer carts and product reviews.**

Built as the team project for the Software Engineering course at Politecnico di Torino (A.Y. 2023/24), covering the whole lifecycle: requirements, GUI prototyping, estimation, implementation and testing.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## Table of contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Testing](#testing)
- [API](#api)
- [Project documentation](#project-documentation)
- [Team](#team)

---

## Overview

EZElectronics (read *EaSy Electronics*) helps managers of electronics stores manage their products and sell them to customers through a dedicated website.

| Role         | What they can do |
| ------------ | ---------------- |
| **Customer** | Browse and filter products, manage a cart, check out, see their purchase history, review products they have bought |
| **Manager**  | Register new product models, record arrivals, update stock, view all carts |
| **Admin**    | Manage users and data across the system (inspect, edit, delete) |

## Screenshots

These are from the V2 GUI prototype ([GUIPrototypeV2.md](GUIPrototypeV2.md)).

| Homepage | Product page |
| :---: | :---: |
| ![Homepage](images/v2/gui/desktop/desktop_1.jpg) | ![Product page](images/v2/gui/desktop/desktop_5.jpg) |
| **Cart** | **Manager: product list** |
| ![Cart](images/v2/gui/desktop/desktop_3.jpg) | ![Product list](images/v2/gui/desktop/desktop_10.jpg) |

## Tech stack

| Layer    | Technologies |
| -------- | ------------ |
| Client   | React 18, TypeScript, React Router, React Bootstrap |
| Server   | Node.js, Express, TypeScript, Passport (local strategy, session-based auth), express-validator |
| Database | SQLite |
| Testing  | Jest, Supertest |
| DevOps   | Docker, Docker Compose, GitLab CI |

## Architecture

The client (port `3000`) talks to a REST API served by the Express server (port `3001`), which persists data in SQLite.

The server is organised in layers, each one depending only on the one below it:

```
routers      →  HTTP routes, input validation, authentication / role checks
controllers  →  business logic
dao          →  data access (SQL queries)
db           →  SQLite connection and databases
```

Domain models live in `components/` and domain-specific errors in `errors/`.

<details>
<summary>Deployment diagram and dependency graph</summary>

![Deployment diagram](images_official/DeploymentV2.png)

![Dependency graph](images/report/dependency_graph.jpg)

</details>

## Repository structure

```
.
├── code/
│   ├── client/                 # React front end
│   └── server/
│       ├── index.ts            # Express entry point
│       ├── src/
│       │   ├── routers/        # Route definitions + auth
│       │   ├── controllers/    # Business logic
│       │   ├── dao/            # Data access objects
│       │   ├── components/     # Domain models (User, Product, Cart, Review)
│       │   ├── errors/         # Custom error classes
│       │   └── db/             # SQLite databases (app + test)
│       ├── test_unit/          # Unit tests (DAO, controller, route)
│       ├── test_integration/   # Integration tests
│       └── test_official/      # Acceptance tests provided by the course
├── images/, images_official/   # Diagrams, GUI prototypes, report images
├── gantt/                      # Gantt charts
├── documents/                  # Source files for the diagrams
├── docker-compose.yml          # Runs client + server
├── docker-compose.test.yml     # Runs the server test suite
└── *.md                        # Project documentation (see below)
```

## Getting started

### Prerequisites

- [Docker](https://www.docker.com/) with Docker Compose, **or**
- [Node.js](https://nodejs.org/) and npm

### Run with Docker

```bash
docker compose up --build
```

- Client: http://localhost:3000
- Server: http://localhost:3001

### Run locally

Start the server:

```bash
cd code/server
npm install
npm start
```

In a second terminal, start the client:

```bash
cd code/client
npm install
npm start
```

## Testing

The server has three test suites, written with Jest and Supertest:

| Suite | Folder | Tests | What it covers |
| ----- | ------ | :---: | -------------- |
| Unit | `test_unit/` | ~300 | DAO, controllers and routes in isolation (dependencies mocked) |
| Integration | `test_integration/` | ~100 | Full request flow against the test database |
| Official | `test_official/` | ~120 | Acceptance tests provided by the course |

Integration followed a bottom-up approach: User → Product → Cart → Review.

```bash
cd code/server
npm run test_unit
npm run test_integration
npm run test_official
npm test                # all suites, with coverage
```

Or run the unit and integration suites in Docker:

```bash
docker compose -f docker-compose.test.yml up --build
```

GitLab CI runs the unit, integration and official suites on every push to `main`.

The full test list, the mapping from functional requirements to tests, and the coverage report are in [TestReport.md](TestReport.md).

![Coverage](images/report/coverage.jpg)

## API

All routes are prefixed with `/ezelectronics`. The full specification is in [API.md](API.md).

| Area | Routes | Examples |
| ---- | ------ | -------- |
| Sessions | `/sessions` | log in, log out, current user |
| Users | `/users` | register, list by role, update profile, delete |
| Products | `/products` | register models, update stock, sell, list available, filter by category/model |
| Carts | `/carts` | current cart, add/remove products, checkout, history |
| Reviews | `/reviews/:model` | add, list, delete reviews of a product |

## Project documentation

The course deliverables were produced in two iterations. V2 introduced the Admin role and product reviews, and changed products from single instances with a unique code to models with a quantity.

| Document | V1 | V2 |
| -------- | :-: | :-: |
| Requirements (team) | [V1](RequirementsDocumentV1.md) | [V2](RequirementsDocumentV2.md) |
| Requirements (official, from the course) | [V1](OfficialRequirementsDocumentV1.md) | [V2](OfficialRequirementsDocumentV2.md) |
| GUI prototype | [V1](GUIPrototypeV1.md) | [V2](GUIPrototypeV2.md) |
| Estimation | [V1](EstimationV1.md) | [V2](EstimationV2.md) |
| Gantt chart | [V1](gantt/gantt_chart.png) | [V2](gantt/V2.pdf) |

Other documents:

- [API.md](API.md): REST API specification
- [TestReport.md](TestReport.md): test cases, requirement coverage, code coverage
- [TimeSheet.md](TimeSheet.md): effort spent per week and activity
- [CHANGELOG.md](CHANGELOG.md): changes to the course specification between versions

## Team

<!-- TODO: fill in -->

| Name | GitHub |
| ---- | ------ |
| Andrea Ongaro | [@your-handle](https://github.com/your-handle) |
| … | … |

The React client, the API specification and the official requirements were provided by the course. The team wrote the requirements, GUI prototypes and estimations, then implemented and tested the server.
