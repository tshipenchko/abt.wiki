Only development compose file is provided in repository. Here is example compose file for production:
```yaml
version: "3.8"

services:
  app:
    build: .
    command: python -m app.cli.webhook
    environment:
      REDIS__HOST: redis
      POSTGRES__HOST: postgres
      POSTGRES__PASSWORD: fixme

    env_file:
      - .env
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: fixme
    volumes:
      - postgres_data:/var/lib/postgresql/data

    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -U postgres" ]
      interval: 1s
      timeout: 1s
      retries: 10

  redis:
    image: redis:7
    volumes:
      - redis-data:/bitnami/redis/data

    healthcheck:
      test: [ "CMD", "redis-cli", "ping" ]
      interval: 1s
      timeout: 1s
      retries: 10

volumes:
  postgres_data:
  redis-data:
```
You that you have to change PostgreSQL's password. Also note that it is only example and needs improvements. 