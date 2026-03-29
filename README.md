## 🐛 Problem Statement

All API endpoints under `/api/v1/` (projects, resources, locations,
maintenance-tickets, and sensor-sites) are currently open — any caller
can create, update, or delete records without any authentication or
authorization check. For a university-wide ICT management platform this
is a critical security gap.

## ✅ Acceptance Criteria

- [ ] Introduce an authentication mechanism (e.g. JWT tokens)
- [ ] Define at least three roles: `admin`, `technician`, `viewer`
- [ ] Protect write operations (POST, PUT, PATCH, DELETE) so only
      `admin` and `technician` can perform them
- [ ] Allow `viewer` role read-only access (GET endpoints only)
- [ ] Return `401 Unauthorized` for unauthenticated requests
- [ ] Return `403 Forbidden` when a role lacks permission
- [ ] Add tests covering all role/permission combinations
- [ ] Update API docs (`/docs`) to reflect secured endpoints

## 🔧 Suggested Approach

1. Add a `users` table with a `role` column to the data model
2. Implement JWT-based login endpoint (`/api/v1/auth/login`)
3. Create a FastAPI dependency (`get_current_user`) to decode
   and validate tokens on protected routes
4. Apply role-checking dependencies to each router

## 📁 Files Likely Affected

- `backend/app/main.py`
- `backend/app/api/` — all routers
- `backend/app/models/` — new User model
- `backend/app/services/` — new auth service
- `backend/tests/` — new auth test cases
- `backend/requirements.txt` — add `python-jose`, `passlib`

## 🏷️ Labels
`enhancement` `security` `backend` `good first issue`

## 📌 Milestone
`v1.1 — Security Hardening`
