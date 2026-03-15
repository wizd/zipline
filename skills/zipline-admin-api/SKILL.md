---
name: zipline-admin-api
description: >-
  Manage Zipline users via admin API: create tenant accounts, obtain their
  API tokens, and delete users with cascade. Use when provisioning or
  tearing down tenants in a multi-tenant Zipline deployment, or when the
  user asks about Zipline admin user management.
---

# Zipline Admin API

Admin-level operations for managing Zipline users as tenants.

## Authentication

Zipline uses encrypted tokens — **not** Bearer tokens.

```
Authorization: <admin_encrypted_token>
```

- The value is the encrypted token directly, no `Bearer ` prefix.
- Format: `base64(timestamp).base64(AES-encrypted raw token)`, encrypted with `CORE_SECRET`.
- Only users with role `ADMIN` or `SUPERADMIN` can call admin endpoints.

## Create User and Obtain API Token

`POST /api/users` does not return the user's token. Provisioning a tenant requires 3 sequential calls.

### Step 1 — Create user

```
POST /api/users
Authorization: <admin_encrypted_token>
Content-Type: application/json

{
  "username": "<tenant_username>",
  "password": "<tenant_password>",
  "role": "USER"
}
```

Response (200): user object with `id`, `username`, `role` — **no token**.

### Step 2 — Login as the new user

```
POST /api/auth/login
Content-Type: application/json

{
  "username": "<tenant_username>",
  "password": "<tenant_password>"
}
```

Response sets `Set-Cookie: zipline_session=...`. Capture this cookie.

### Step 3 — Retrieve encrypted API token

```
GET /api/user/token
Cookie: zipline_session=<session_value>
```

Response (200):

```json
{ "token": "<encrypted_api_token>" }
```

This `token` is what the tenant uses in `Authorization` for all their own API calls.

### curl example

```bash
ZIPLINE_URL="https://your-zipline.example.com"
ADMIN_TOKEN="<admin_encrypted_token>"

# 1. Create user
curl -s -X POST "${ZIPLINE_URL}/api/users" \
  -H "Authorization: ${ADMIN_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"username": "tenant-alice", "password": "s3cureP@ss!", "role": "USER"}'

# 2. Login as new user
curl -s -X POST "${ZIPLINE_URL}/api/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "tenant-alice", "password": "s3cureP@ss!"}' \
  -c /tmp/zl_cookies.txt

# 3. Get encrypted token
curl -s "${ZIPLINE_URL}/api/user/token" -b /tmp/zl_cookies.txt
rm -f /tmp/zl_cookies.txt
```

### Python example

```python
import requests

def provision_tenant(base_url: str, admin_token: str, username: str, password: str) -> dict:
    """Create user + retrieve their API token. Returns {"user": {...}, "token": "..."}."""
    user_resp = requests.post(
        f"{base_url}/api/users",
        headers={"Authorization": admin_token},
        json={"username": username, "password": password, "role": "USER"},
    )
    user_resp.raise_for_status()

    session = requests.Session()
    session.post(f"{base_url}/api/auth/login", json={"username": username, "password": password}).raise_for_status()
    token = session.get(f"{base_url}/api/user/token").json()["token"]

    return {"user": user_resp.json(), "token": token}
```

## Delete User

```
DELETE /api/users/<user_id>
Authorization: <admin_encrypted_token>
Content-Type: application/json

{
  "delete": true
}
```

- `"delete": true` — cascades deletion to all files and URLs owned by the user.
- `"delete": false` or omitted — deletes only the user record (files become orphaned).

Response (200): the deleted user object.

### curl example

```bash
curl -s -X DELETE "${ZIPLINE_URL}/api/users/<user_id>" \
  -H "Authorization: ${ADMIN_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"delete": true}'
```

### Python example

```python
def delete_tenant(base_url: str, admin_token: str, user_id: str, cascade: bool = True) -> dict:
    resp = requests.delete(
        f"{base_url}/api/users/{user_id}",
        headers={"Authorization": admin_token},
        json={"delete": cascade},
    )
    resp.raise_for_status()
    return resp.json()
```

## List Users

```
GET /api/users
Authorization: <admin_encrypted_token>
```

Optional query: `?noincl=true` to exclude the current admin from results.

Response (200): array of user objects.

## Error Codes

| Code | Meaning |
|------|---------|
| 1040 | Username already exists |
| 2001 | Invalid token |
| 3000 | Not an administrator |
| 3008 | Cannot assign role higher than own |
| 3009 | Cannot interact with user of equal/higher role |
| 3010 | Cannot delete yourself |
| 4009 | User not found |
