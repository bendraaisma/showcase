# Showcase Product Catalogue

A full-stack product catalogue demo with an Angular storefront, Spring Boot, Quarkus, Micronaut, and Django REST APIs, PostgreSQL persistence, and Garage-hosted product images. The frontend provides product search and category filters, plus a shopping cart stored in the browser.

## Architecture

```text
Browser
  ├── Angular app (localhost:4200)
  │     └── /api/{springboot|quarkus|micronaut|django}/products → Nginx
  ├── Spring Boot API (localhost:8080) ──────────────────────────┐
  ├── Quarkus API (localhost:8081) ──────────────────────────────┤
  ├── Micronaut API (localhost:8082) ────────────────────────────┤
  ├── Django API (localhost:8083) ───────────────────────────────┤
  │                                                             ▼
  │                                                    PostgreSQL (localhost:5432)
  └── product image URLs ─────────────────────────────→ Garage web (localhost:3902)
```

Spring Boot, Quarkus, Micronaut, and Django independently implement the same `GET /api/products` contract. The Angular app lets you select which API supplies the catalogue. Each backend uses its own PostgreSQL schema and migrations to create and seed its catalogue. The API returns image URLs; Garage serves the image files separately.

The cart and active catalogue filters are persisted in the browser's `localStorage`. They are not stored by the backend, and the API currently exposes read-only product data.

## Repository Layout

```text
backend/springboot/       Spring Boot API and database migrations
backend/quarkus/          Quarkus API and database migrations
backend/micronaut/        Micronaut API and database migrations
backend/jango/            Django API and database migrations
frontend/angular/         Angular storefront
infrastructure/           Local Docker Compose stack and Garage/PostgreSQL setup
```

The backend, frontend, and infrastructure directories are Git submodules. Clone with submodules:

```bash
git clone --recurse-submodules <repository-url>
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Run the Full Stack

**Prerequisite:** Docker with the Compose plugin.

From the Showcase repository root:

```bash
docker compose -f infrastructure/development/docker/docker-compose.yml up --build
```

For a detached run:

```bash
docker compose -f infrastructure/development/docker/docker-compose.yml up --build -d
```

| Service | URL |
| ------- | --- |
| Angular storefront | <http://localhost:4200> |
| Spring Boot API | <http://localhost:8080/api/products> |
| Quarkus API | <http://localhost:8081/api/products> |
| Micronaut API | <http://localhost:8082/api/products> |
| Django API | <http://localhost:8083/api/products> |
| Garage-hosted images | <http://showcase-images.web.garage.localhost:3902/> |

Compose starts PostgreSQL, all four API implementations, Angular, Garage, and a one-shot `garage-import` service that syncs the files in `infrastructure/development/docker/data` to the Garage bucket. To sync the files again after adding or changing them, run:

```bash
docker compose -f infrastructure/development/docker/docker-compose.yml run --rm garage-import
```

The `.localhost` image hostname should resolve to your local machine. If it does not resolve on your system, add this entry to your hosts file:

```text
127.0.0.1 showcase-images.web.garage.localhost
```

Stop the stack with:

```bash
docker compose -f infrastructure/development/docker/docker-compose.yml down
```

The named PostgreSQL and Garage volumes are kept when the stack is stopped. Removing those volumes with `down -v` deletes their persisted data.

## Local Development

For service-specific setup, build, and test instructions, see:

- [Angular storefront](frontend/angular/README.md)
- [Spring Boot API](backend/springboot/README.md)
- [Quarkus API](backend/quarkus/README.md)
- [Micronaut API](backend/micronaut/README.md)
- [Django API](backend/jango/README.md)

The Angular development proxy forwards `/api/springboot/**`, `/api/quarkus/**`, `/api/micronaut/**`, and `/api/django/**` to localhost ports `8080`, `8081`, `8082`, and `8083`.

## Configuration and Local-Only Defaults

Compose supports these environment variables. Set them in your shell or a `.env` file when running Compose from the repository root.

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `ANGULAR_PORT` | `4200` | Host port for the Angular app |
| `SPRINGBOOT_PORT` | `8080` | Host port for the Spring Boot API |
| `QUARKUS_PORT` | `8081` | Host port for the Quarkus API |
| `MICRONAUT_PORT` | `8082` | Host port for the Micronaut API |
| `DJANGO_PORT` | `8083` | Host port for the Django API |
| `POSTGRES_PORT` | `5432` | Host port for PostgreSQL |
| `APP_DB_NAME` | `showcase` | PostgreSQL database name |
| `APP_DB_USER` | `showcase` | PostgreSQL username |
| `APP_DB_PASSWORD` | `change-me` | PostgreSQL password |
| `GARAGE_S3_PORT` | `3900` | Garage S3 API host port |
| `GARAGE_WEB_PORT` | `3902` | Garage web host port |
| `GARAGE_ADMIN_PORT` | `3903` | Garage admin host port |
| `GARAGE_ACCESS_KEY_ID` | local placeholder | Garage S3 access key |
| `GARAGE_SECRET_ACCESS_KEY` | local placeholder | Garage S3 secret key |
| `GARAGE_BUCKET` | `showcase-images` | Garage bucket name |

The database password and Garage S3 credentials in the Compose configuration are development placeholders, not production secrets. Garage's admin token and RPC secret in `infrastructure/development/docker/garage.toml` are also local-only defaults. The API has no authentication, and some service ports are exposed on the host. Do not use these defaults or expose this stack to an untrusted network.
