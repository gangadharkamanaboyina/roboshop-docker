# Roboshop Docker

Dockerfiles and Docker Compose setup for running the Roboshop microservices locally.

## Services Included

- **Data stores & broker:** `mongodb`, `redis`, `mysql`, `rabbitmq`
- **Application services:** `catalogue`, `user`, `cart`, `shipping`, `payment`, `frontend`

> **Note:** The `dispatch` Go service (documented in `roboshop-docs/11-dispatch.MD`) is not yet included in this repository.

## Usage

1. Copy `.env.example` to `.env` and adjust credentials if needed:
   ```bash
   cp .env.example .env
   ```
   Keep `MYSQL_DATABASE`, `MYSQL_USER`, and `MYSQL_PASSWORD` aligned with `mysql/db/app-user.sql` and `shipping/src/main/java/com/instana/robotshop/shipping/JpaConfig.java`.

2. Build and start the stack:
   ```bash
   docker compose up --build -d
   ```

3. Open http://localhost in your browser.
