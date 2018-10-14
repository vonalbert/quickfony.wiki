Test the application in production mode with this docker-compose override file.

Copy it somewhere in your system and test with
`docker-compose -f docker-compose.yaml -f path/to/your/production.yaml up`

```
version: '3.4'

services:
    app:
        env_file: .env
        environment:
            DOCKER_BUILD_ENVIRONMENT: prod

    reverse-proxy:
        restart: always
        ports:
            - "80:80"
            - "443:443"

    server:
        restart: always
        labels:
            - "traefik.frontend.rule=Host: app.localhost, www.app.localhost"

    database:
        restart: always
        env_file: .env
```

Basically this configuration won't use volume bindings, but the image version of the application copied in Dockerfile.
