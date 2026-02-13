# API and database mapping

## Auth (users table)

| API | Method | DB / logic | Frontend |
|-----|--------|------------|----------|
| **POST /register** | body: name, email, password | Insert into **users**; return UserOut | RegisterPage → then login |
| **POST /login** | body: email, password | Query **users** by email, verify password; JWT with sub=user_id; return access_token + **user** | LoginPage → store token + user, go to dashboard |
| **GET /me** | header: Authorization Bearer &lt;token&gt; | Decode JWT → users.user_id → return UserOut | Used on app load / refresh when token exists |

**Login flow (correct map):**
1. Frontend: POST /login with email, password.
2. Backend: Find user in **users**, check password → create JWT (sub=user_id, role) → return `{ access_token, token_type, user }`.
3. Frontend: Save token; use **user** from response (no /me call right after login); go to dashboard.

**If you see "Incorrect email or password":**
- Email not registered → use **Register here** to create account (e.g. teja1@gmail.com).
- Wrong password → use the password you set at register.

## Other APIs

| API | DB / logic |
|-----|------------|
| GET /api/model-info | model_versions, active model |
| POST /api/predict | mobile_specs (optional user_id), ML model |
| POST /api/explain | ML explainability |
| GET /api/my-predictions | mobile_specs for current user |
| GET /admin/stats | users, mobile_specs, model_versions |
| POST /api/train | training_data, model_versions |

## Backend URL

- Frontend uses **http://localhost:8000**. Start backend with: `cd backend` then `python run_server.py`.
