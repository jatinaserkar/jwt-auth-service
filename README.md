# JWT Auth Service

A compact Python 3.10+ example of password hashing, JWT authentication, and role-based access control (RBAC).

## Features
- User registration with salted PBKDF2-HMAC-SHA256 password hashes.
- HS256-signed JWTs with issued-at and expiration claims.
- Token decoding and explicit invalid/expired-token errors.
- `admin` and `user` roles with permission checks.
- Pytest coverage for login, token validation, expiration, and role access.

## Setup
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Quick start
```python
from auth_service import AuthService

auth = AuthService(secret_key="replace-this-with-a-long-random-secret")
auth.register("jaas", "a-strong-password", role="user")
token = auth.login("jaas", "a-strong-password")
claims = auth.authorize(token, required_role="user")
print(claims["sub"])
```

Set `JWT_SECRET_KEY` in the environment in place of passing a key directly. Never commit production secrets.

## Run tests
Run from the repository root:
```bash
python -m pytest -q
```

## Security and scope notes
This is an educational, in-memory mini-service, not a complete production identity platform. User records are lost on restart; add a database, rate limiting, account lockout, key rotation, HTTPS, audit logging, and a managed secret store before production use. Use a unique, high-entropy secret and keep it private.
