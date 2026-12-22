# Airline Booking System

A full-stack airline booking platform with a Next.js frontend and two separately maintained backend implementations: Spring Boot/Java and NestJS/TypeScript.

## Project layout

- [`backend/java/`](./backend/java/README.md) — Spring Boot API and Maven project.
- [`backend/node/`](./backend/node/README.md) — NestJS API and Node.js project.
- [`frontend/`](./frontend/README.md) — Next.js application.
- [`config/`](./config/README.md) — repository-wide runtime configuration, including Docker Compose.
- [`infrastructure/scripts/`](./infrastructure/scripts/) — deployment and operations scripts.

## Development

Run the Spring Boot backend:

```bash
cd backend/java
mvn spring-boot:run
```

Run the NestJS backend and frontend in separate terminals:

```bash
cd backend/node
npm ci
npm run start:dev
```

```bash
cd frontend
npm ci
npm run dev
```

The backend implementations both use port 3001 by default; run only one at a time unless configured to use different ports. To start the Docker Compose stack, run `docker compose -f config/docker-compose.yml up --build` from the repository root.

## CI/CD

GitHub Actions workflows are maintained in `.github/workflows/`.

## License

Apache-2.0