# First-Time Usage

## Overview

Simple Secrets Manager is a lightweight secrets management service designed for small-scale setups and homelabs. It provides secure storage and retrieval of secrets with minimal resource utilization.

## Authentication

> [!NOTE]
> Register for a User Pass account, generate an API token, and use it to manage secrets. This ensures that secrets cannot be accessed without authentication and that tokens have a TTL enforced. **You cannot manage secrets without authentication**.

Replace `{your-instance}` with your container or service hostname in all examples below. For complete API documentation, visit `http://{your-instance}/api`.

<p align="center"><img src="https://github.com/user-attachments/assets/8a37ea7d-088e-472b-90ee-2e351c0f34e5" alt="Swagger Docs Screenshot" height="300px;"></p>
<p align="center"><em>Fig: Swagger API documentation</em></p>

### 1. Register your first User

```bash
curl -X POST 'http://{your-instance}/api/auth/userpass/register' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'username=john&password=SECURE_PASSWORD'
```

### 2. Generate an API Token

Create a Base64-encoded string of `username:password` for the Basic auth header:

<p align="center"><img src="https://github.com/user-attachments/assets/5c20d6e5-b0e8-4011-a3e1-55a22606fce6" alt="Swagger Docs Screenshot" height="300px;"></p>
<p align="center"><em>Fig: Basic authorization docs in Swagger UI</em></p>

```bash
curl -X GET 'http://{your-instance}/api/auth/tokens' \
  -H 'accept: application/json' \
  -H 'Authorization: Basic base64(username:password)'
```

Response:

```json
{
  "token": "1234567897e78200abcdefg3166c0b510f5ffb64afda87376cfab65123456789",
  "status": "OK"
}
```

This token expires after 30 minutes. To refresh, simply generate a new token using the same endpoint.

## Working with Secrets

All secret operations require your token in the `X-API-KEY` header.

<p align="center"><img src="https://github.com/user-attachments/assets/77b262e6-17d0-4240-ae93-5bd7d927390a" alt="Swagger Docs Screenshot" height="300px;"></p>
<p align="center"><em>Fig: Token (apiKey) authorization docs in Swagger UI</em></p>

### Store a Secret (`/api/secrets/kv/{path}/{key}`)

```bash
curl -X POST 'http://{your-instance}/api/secrets/kv/my-app/db-password' \
  -H 'accept: application/json' \
  -H 'X-API-KEY: your-token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'value=MySecureDbPassword123'
```

Response shows `null` for the value as a security measure to prevent leaking secrets in logs:

```json
{
  "path": "my-app",
  "key": "db-password",
  "value": null,
  "status": "success"
}
```

### Retrieve a Secret

```bash
curl -X GET 'http://{your-instance}/api/secrets/kv/my-app/db-password' \
  -H 'accept: application/json' \
  -H 'X-API-KEY: your-token'
```
