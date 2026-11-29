# nestjs-graphql-schema-first

> A code-first GraphQL reference service built on NestJS 11 and Apollo Server 4, demonstrating type-safe schema generation, resolver architecture, and in-memory CRUD operations.

**Inception (First Commit):** `2025-02-12` • **Batch / Horizon:** `Batch 2024–2025` • **Architecture Domain:** `GraphQL API Architecture / Schema First`

---

## 📌 Architecture & Overview

`nestjs-graphql-schema-first` serves as an architectural blueprint and proof of concept for constructing declarative, type-safe GraphQL APIs within the **NestJS 11** ecosystem using **Apollo Server v4** (`@nestjs/apollo`). Rather than maintaining decoupled Schema Definition Language (`.gql` / `.graphql`) schema contracts manually (Schema-First), this application employs a **Code-First** development paradigm: the runtime GraphQL schema is dynamically compiled from decorated TypeScript classes (`@ObjectType`, `@Field`, `@InputType`, `@ArgsType`, `@Resolver`).

```
                    ┌─────────────────────────────────────────┐
                    │    Client / Apollo Sandbox (Playground)  │
                    │         http://localhost:3000/graphql   │
                    └────────────────────┬────────────────────┘
                                         │ HTTP POST (GraphQL)
                                         ▼
                    ┌─────────────────────────────────────────┐
                    │      NestJS HTTP / Express Adapter      │
                    │   GraphQLModule (ApolloDriverConfig)    │
                    └────────────────────┬────────────────────┘
                                         │
                                         ▼
                    ┌─────────────────────────────────────────┐
                    │              UsersResolver              │
                    │    @Query / @Mutation Field Handlers    │
                    └────────────────────┬────────────────────┘
                                         │ Injected Service
                                         ▼
                    ┌─────────────────────────────────────────┐
                    │              UsersService               │
                    │      In-Memory State Orchestration      │
                    └────────────────────┬────────────────────┘
                                         │
                                         ▼
                    ┌─────────────────────────────────────────┐
                    │      In-Memory Volatile Collection      │
                    │          `User[]` (UUID-indexed)        │
                    └─────────────────────────────────────────┘
```

* **Context:** Architectural proof-of-concept demonstrating NestJS 11 and Apollo Driver integration, zero-boilerplate code-first schema synthesis, and domain separation across resolvers, DTOs, entities, and services.
* **Key Patterns:**
  * **Code-First GraphQL Schema Synthesis:** Automatic schema derivation via `@nestjs/graphql` decorators with `autoSchemaFile: true`, eliminating runtime discrepancies between TypeScript interface types and GraphQL AST schemas.
  * **Layered Architectural Separation:** Strict isolation between presentation/transport adapters (`UsersResolver`), domain data structures (`entities/user.entity.ts`), input contracts (`dto/input`, `dto/args`), and state orchestration (`UsersService`).
  * **Interactive Explorer Integration:** Integrated Apollo Sandbox / GraphQL Playground hosted at `/graphql` for real-time document inspection and mutation execution.
  * **Deterministic Identifier Generation:** Domain entities are assigned RFC 4122 v4 UUIDs via `uuid` upon persistence.

---

## 🛠 Tech Stack

* **Runtime & Framework:** Node.js (`>= 22`), NestJS `11.0.10`, Express (`@nestjs/platform-express` `11.0.10`)
* **GraphQL Engine:** GraphQL `16.10.0`, `@apollo/server` `4.11.3`, `@nestjs/apollo` `13.0.3`, `@nestjs/graphql` `13.0.3`, `graphql-tools` `9.0.13`
* **Transpilation & Tooling:** TypeScript `5.7.3`, SWC (`@swc/cli` `0.6.0`, `@swc/core` `1.10.17`), Nest CLI `11.0.3`, pnpm
* **Data Validation & Transformation:** `class-validator` `0.14.1`, `class-transformer` `0.5.1`, `uuid` `11.0.5`, `reflect-metadata` `0.2.2`
* **Testing & Quality Assurance:** Jest `29.7.0`, `ts-jest` `29.2.5`, Supertest `7.0.0`, ESLint `9.20.1` (Flat Config), Prettier `3.5.1`

---

## ✨ Features & Endpoints

* **Code-First User Entity Model:** Type-safe domain definition encompassing user identifiers, emails, integer ages, and nullable subscription flags.
* **User Lifecycle Mutations:** Resolvers for entity creation (`createUser`), partial mutation updates (`updateUser`), and targeted deletion (`deleteUser`).
* **Granular & Multi-Entity Queries:** Single-record lookups by unique identifier (`user`) alongside bulk multi-ID lookups (`users`).
* **Integrated Query Document:** Ships with an out-of-the-box `query.gql` file providing tested queries and mutations for Apollo Sandbox execution.

### GraphQL Operations Specification

| Operation Type | Operation Name | Arguments / Input | Return Type | Description |
|---|---|---|---|---|
| `Mutation` | `createUser` | `createUserData: CreateUserInput!` | `User!` | Instantiates a new user with generated UUID v4 and `isSubscribed: false` default. |
| `Query` | `user` | `userId: String!` (`GetUserArgs`) | `User` *(Nullable)* | Resolves a single user by UUID. Throws `NotFoundException` if absent. |
| `Query` | `users` | `userIds: [String!]!` (`GetUsersArgs`) | `[User]!` | Resolves a list of users corresponding to an array of UUIDs. |
| `Mutation` | `updateUser` | `updateUserData: UpdateUserInput!` | `User!` | Selectively mutates `age` or `isSubscribed` fields for an existing user. |
| `Mutation` | `deleteUser` | `deleteUserData: DeleteUserInput!` | `User!` | Removes a user from the in-memory array and returns the removed record. |

### Schema Data Contracts

#### GraphQL Types
```graphql
type User {
  userId: String!
  email: String!
  age: Int!
  isSubscribed: Boolean
}

input CreateUserInput {
  email: String!
  age: Float!
}

input UpdateUserInput {
  userId: String!
  age: Float
  isSubscribed: Boolean
}

input DeleteUserInput {
  userId: String!
}
```

#### Sample Query Operations (`query.gql`)

```graphql
# Create a new user
mutation CreateUser {
  createUser(createUserData: { email: "mail@email.com", age: 33 }) {
    userId
    email
    age
    isSubscribed
  }
}

# Fetch single user
query GetUser($userId: String!) {
  user(userId: $userId) {
    userId
    email
    age
    isSubscribed
  }
}

# Fetch multiple users
query GetUsers($userIds: [String!]!) {
  users(userIds: $userIds) {
    userId
    email
    isSubscribed
  }
}

# Update user subscription
mutation UpdateUser($userId: String!) {
  updateUser(
    updateUserData: { userId: $userId, isSubscribed: true }
  ) {
    userId
    isSubscribed
  }
}

# Delete user
mutation DeleteUser($userId: String!) {
  deleteUser(deleteUserData: { userId: $userId }) {
    userId
  }
}
```

---

## 🚀 Getting Started

### Prerequisites

* **Node.js**: Version `>= 22.x` (or LTS `^20.x`)
* **Package Manager**: `pnpm` (recommended, lockfile provided) or `npm` / `yarn`

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/poc-nestjs-graphql-schema-first.git
cd poc-nestjs-graphql-schema-first

# Install dependencies using pnpm
pnpm install
# Alternatively, via npm
# npm install
```

### Environment Configuration

The application is configured to run with standard defaults and does not strictly require an external `.env` file for baseline execution. You can configure an optional runtime port via environment variables:

```bash
PORT=3000
```

### Running the Application

```bash
# Start in watch mode (Development)
pnpm run start:dev

# Start in standard mode
pnpm run start

# Build production bundle using SWC/Nest CLI
pnpm run build

# Start production build
pnpm run start:prod
```

Once running, navigate to the Apollo Sandbox explorer in your browser:
* **Interactive Explorer:** `http://localhost:3000/graphql`

### Running Tests

```bash
# Execute unit tests
pnpm test

# Run tests in watch mode
pnpm run test:watch

# Generate test coverage reports
pnpm run test:cov

# Run end-to-end (e2e) tests
pnpm run test:e2e
```

---

## 🔍 Engineering Notes & Architectural Observations

* **In-Memory Volatility `[TECHNICAL DEBT]`:** State is stored within an in-memory array (`private users: User[] = []`) inside `UsersService`. Process terminations, restarts, or multi-instance deployments will cause immediate state loss or desynchronization. Production deployments require persistent storage (e.g. PostgreSQL, Redis, or MongoDB) via Prisma or TypeORM.
* **Array Splice Anomaly on Deletion:** `UsersService.remove` calculates index via `findIndex`. In the event of a missing `userId`, `findIndex` returns `-1`. Executing `this.users.splice(-1, 1)` will unintentionally delete the last element in the array. Guard clauses should be introduced to validate index existence before splicing.
* **Bulk Resolution Exception Propagation:** `UsersService.findAll` evaluates `getUsersArgs.userIds.map(userId => this.findOne({ userId }))`. Because `findOne` throws an immediate `NotFoundException` when any single record is absent, querying an array containing one invalid ID causes the entire query to fail rather than returning partial results.
* **Global ValidationPipe Decoupling:** While input classes define `class-validator` rules (`@IsNotEmpty`, `@IsEmail`), `app.useGlobalPipes(new ValidationPipe())` is not registered in `main.ts`. Incoming payloads will bypass declarative validation unless global or scoped validation pipes are bound.

---

## 📄 License & Author

* **License:** UNLICENSED (Proprietary educational reference)
* **Author:** [@fabogit](https://github.com/fabogit)
