# Showcase Product Catalogue

A full-stack product catalogue demo with an Angular storefront, an Ionic mobile app, Spring Boot, Quarkus, Micronaut, Django, FastAPI, ASP.NET Core, and NestJS REST APIs, PostgreSQL persistence, and Garage-hosted product images. The clients provide product search and category filters, plus a locally stored shopping cart.

Both clients also offer a Product Assistant. Spring Boot currently implements the AI endpoints using Groq; the assistant appears offline when the selected backend has no available AI status endpoint.

The mobile app has an [experimental Linux iOS build with xtool](mobile/ionic/README.md#linux-ios-build-with-xtool), separate from the Android Docker build. iOS signing and device installation have not been verified.

Watch [Draaisma Tech Showcase | Repository Walkthrough & Web/Mobile Development Setup](https://draaisma.tech/showcase-video) for a walkthrough of the repository and its web and mobile development setup.

## Code quality

Visit [SonarQube](https://sonar.draaisma.tech) to explore the project's code analysis and available coverage results. The backend, Angular, and Ionic CI jobs publish test reports and coverage to GitLab; their default-branch SonarQube jobs import the corresponding coverage reports. See the [backend](backend/README.md#sonarqube-analysis), [frontend](frontend/README.md#sonarqube-analysis), and [mobile](mobile/README.md) READMEs for details.

## Architecture

```text
Browser
  ├── Angular app (localhost:4200)
  │     └── /api/{springboot|quarkus|micronaut|django|fast|aspnet|nestjs}/products → Nginx
  ├── Spring Boot API (localhost:8080) ──────────────────────────┐
  ├── Quarkus API (localhost:8081) ──────────────────────────────┤
  ├── Micronaut API (localhost:8082) ────────────────────────────┤
  ├── Django API (localhost:8083) ───────────────────────────────┤
  ├── FastAPI (localhost:8084) ──────────────────────────────────┤
  ├── ASP.NET Core API (localhost:8085) ─────────────────────────┤
  ├── NestJS API (localhost:8086) ───────────────────────────────┤
  │                                                              ▼
  │                                                    PostgreSQL (localhost:5432)
  └── Angular-resolved image URLs ────────────────────→ Garage web (localhost:3902)
```

Spring Boot, Quarkus, Micronaut, Django, FastAPI, ASP.NET Core, and NestJS independently implement the same `GET /api/products` contract. The Angular app lets you select which API supplies the catalogue. Each backend uses its own PostgreSQL schema and migrations to create and seed its catalogue. The API returns image paths; Angular resolves them using its configured Garage image base URL, and Garage serves the image files separately.

Angular and Ionic call `/api/{backend}/ai/status` and `/api/{backend}/ai/chat` for the selected backend. The development proxies and Nginx remove the backend segment; Spring Boot exposes these endpoints directly at `/api/ai/status` and `/api/ai/chat`.

The cart and active catalogue filters are persisted in the browser's `localStorage`. They are not stored by the backend, and the API currently exposes read-only product data.

The Compose stack uses PostgreSQL for all backend APIs; Django and FastAPI also support SQLite for standalone local development. The APIs do not connect to Garage. Garage is needed when the Angular app displays product images.

## API documentation

Open the [API Explorer](http://localhost:4200/api-explorer/) from the Showcase header or directly in your browser. Select a backend to view its OpenAPI document and use Swagger UI's **Try it out** against that backend. Each backend also redirects its root URL to its own Swagger UI when accessed directly; the default local ports are listed below.

The [shared OpenAPI contract](backend/api-contract/openapi.yaml) describes the common read-only catalogue API. Spring Boot's AI endpoints are an implementation-specific extension. See the [backend README](backend/README.md#shared-api-contract) for contract checks and current limitations.

## Repository Layout

```text
backend/springboot/       Spring Boot API and database migrations
backend/quarkus/          Quarkus API and database migrations
backend/micronaut/        Micronaut API and database migrations
backend/jango/            Django API and database migrations
backend/fast/             FastAPI service and Alembic migrations
backend/aspnet/           ASP.NET Core API and EF Core migration
backend/nestjs/           NestJS API and TypeORM migration
frontend/angular/         Angular storefront
mobile/ionic/             Ionic mobile app and Android debug APK service
mobile/xtool-ios/         Experimental Linux iOS build tool
infrastructure/           Local Docker Compose stack and Garage/PostgreSQL setup
```

The backend, frontend, mobile, and infrastructure directories are Git submodules. Clone with submodules:

```bash
git clone --recurse-submodules <repository-url>
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Run the Full Stack

**Prerequisite:** Docker with the Compose plugin.

To enable the Spring Boot Product Assistant, enter your Groq API key in the Bash terminal
before starting the stack:

```bash
read -rs -p "Groq API key: " GROQ_API_KEY; echo
export GROQ_API_KEY
```

The key is not displayed or saved in shell history. Run Compose in the same terminal and
do not commit the key. Without it, the Product Assistant remains unavailable. See the
[Spring Boot README](backend/springboot/README.md) for running the API with Gradle.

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
| API Explorer | <http://localhost:4200/api-explorer/> |
| Android debug APK | <http://localhost:4200/download/showcase-debug.apk> |
| Spring Boot API | <http://localhost:8080/api/products> |
| Quarkus API | <http://localhost:8081/api/products> |
| Micronaut API | <http://localhost:8082/api/products> |
| Django API | <http://localhost:8083/api/products> |
| FastAPI | <http://localhost:8084/api/products> |
| ASP.NET Core API | <http://localhost:8085/api/products> |
| NestJS API | <http://localhost:8086/api/products> |
| Garage-hosted images | <http://showcase-images.web.garage.localhost:3902/> |

For an individual backend's Swagger UI, open its root URL instead of `/api/products`, for example <http://localhost:8080/> for Spring Boot. Rebuild the relevant containers after pulling application changes.

Compose starts PostgreSQL, all seven API implementations, Angular, the Ionic debug APK download service, Garage, and a one-shot `garage-import` service that syncs the files in `infrastructure/development/docker/data` to the Garage bucket. The APK build downloads the Android SDK and may take longer than the other services. To sync the files again after adding or changing them, run:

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

## Kubernetes deployment

The infrastructure pipeline deploys PostgreSQL and Garage automatically to the `staging-showcase` namespace. Its production deployment to `showcase` is manual. Deploy infrastructure before the applications; its production deployment must be promoted before production apps can use the database and image services.

The backend pipeline deploys changed apps to staging automatically. Each `production_<app>` job is a manual promotion of that app's staged image to `showcase`. Backend Services are internal `ClusterIP` Services; the frontend reaches them by Service name. The frontend pipeline deploys to staging automatically and provides a manual `production_manual` deployment. Its public URLs are <https://staging-showcase.draaisma.tech> and <https://showcase.draaisma.tech>. The mobile pipeline likewise deploys the debug APK service to staging automatically and promotes it to production manually.

The frontend's Nginx proxy routes API requests to the backend Services, image requests to Garage's web Service, `showcase-garage.<namespace>.svc.cluster.local:3902`, and `/download/` to `ionic-apk.<namespace>.svc.cluster.local:80`. These Services must be available in the frontend's target namespace. The APK is a debug build, not a release-signed APK. See the [infrastructure README](infrastructure/README.md), [backend README](backend/README.md), [frontend README](frontend/README.md), and [mobile README](mobile/README.md) for deployment prerequisites and details.

## Local Development

For service-specific setup, build, and test instructions, see:

- [Angular storefront](frontend/angular/README.md)
- [Ionic mobile app](mobile/ionic/README.md)
- [Spring Boot API](backend/springboot/README.md)
- [Quarkus API](backend/quarkus/README.md)
- [Micronaut API](backend/micronaut/README.md)
- [Django API](backend/jango/README.md)
- [FastAPI](backend/fast/README.md)
- [ASP.NET Core API](backend/aspnet/README.md)
- [NestJS API](backend/nestjs/README.md)

The Angular development proxy forwards `/api/springboot/**`, `/api/quarkus/**`, `/api/micronaut/**`, `/api/django/**`, `/api/fast/**`, `/api/aspnet/**`, and `/api/nestjs/**` to localhost ports `8080` through `8086`.

## Configuration and Local-Only Defaults

Compose supports these environment variables. Set them in your shell, or specify an environment file using Compose's `--env-file` option. Keep credentials out of version control.

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `ANGULAR_PORT` | `4200` | Host port for the Angular app |
| `SPRINGBOOT_PORT` | `8080` | Host port for the Spring Boot API |
| `QUARKUS_PORT` | `8081` | Host port for the Quarkus API |
| `MICRONAUT_PORT` | `8082` | Host port for the Micronaut API |
| `DJANGO_PORT` | `8083` | Host port for the Django API |
| `FAST_PORT` | `8084` | Host port for the FastAPI service |
| `ASPNET_PORT` | `8085` | Host port for the ASP.NET Core API |
| `NESTJS_PORT` | `8086` | Host port for the NestJS API |
| `IONIC_APK_PORT` | `8087` | Loopback host port for the debug APK download service |
| `POSTGRES_PORT` | `5432` | Host port for PostgreSQL |
| `APP_DB_NAME` | `showcase` | PostgreSQL database name |
| `APP_DB_USER` | `showcase` | PostgreSQL username |
| `APP_DB_PASSWORD` | `change-me` | PostgreSQL password |
| `GROQ_API_KEY` | *(empty)* | Server-side Groq API key for the Spring Boot Product Assistant |
| `GARAGE_S3_PORT` | `3900` | Garage S3 API host port |
| `GARAGE_WEB_PORT` | `3902` | Garage web host port |
| `GARAGE_ADMIN_PORT` | `3903` | Garage admin host port |
| `GARAGE_ACCESS_KEY_ID` | local placeholder | Garage S3 access key |
| `GARAGE_SECRET_ACCESS_KEY` | local placeholder | Garage S3 secret key |
| `GARAGE_BUCKET` | `showcase-images` | Garage bucket name |

The Spring Boot [configuration reference](backend/springboot/README.md#configuration) lists the additional `AI_*` settings supported by Compose. Changing `GARAGE_BUCKET` also requires updating the bucket hostname in the Angular Nginx configuration and both development proxies.

The database password and Garage S3 credentials in the Compose configuration are development placeholders, not production secrets. Garage's admin token and RPC secret in `infrastructure/development/docker/garage.toml` are also local-only defaults. The API has no authentication, and some service ports are exposed on the host. Do not use these defaults or expose this stack to an untrusted network.
