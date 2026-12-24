# About paperless-ngx
[![Publish levell paperless docker image](https://github.com/jimmylevell/paperless-ngx/actions/workflows/action.yml/badge.svg)](https://github.com/jimmylevell/paperless-ngx/actions/workflows/action.yml)

Paperless service of levell.

## Frameworks used
- paperless-ngx

# Docker image details
## Postgres
Base image: paperless-ngx
Exposed ports: 5432
Additional installed resources:
- Troubleshooting: vim, net-tools, dos2unix


### Configuration
Store the secret of the admin user in docker secret
```
printf paperlesspassword | docker secret create paperless_password -
```

Create the secret key once, before the first deployment. Paperless does not start without it.
Changing it later signs out all users.
```
openssl rand -base64 48 | tr -d '\n' | docker secret create paperless_secret_key -
```

Do not set ENV_SECRETS_DEBUG in production, it prints all expanded secrets to the container log.

# Deployment
## General
Service: paperless

Data Path: /home/docker/levell/paperless/

## Postgres
### General
Access URL: none

### Attached Networks
- levell - access to levell services
