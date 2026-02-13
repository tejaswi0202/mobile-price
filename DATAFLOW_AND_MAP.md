# Data Flow & Backend–Frontend–Database Map

This document maps how data flows between **Frontend**, **Backend API**, and **Database** so the system is correct and 100% working for ML prediction and all screens.

---

## 1. User Flow (Step-by-Step)

```
Visitor → Landing (/) → Login / Register
    → Dashboard (/dashboard)
    → Predict Price (/predict) → [Submit] → Prediction Result + Explainable AI (same page)
    → Chatbot (/chatbot)
    → History (/history)
    → Profile (/profile)
    → AI Models (/models)

Admin: Login (admin role) → Admin (/admin) → Dataset info, Retrain, Analytics
```

---

## 2. Backend API ↔ Frontend Screen Map

| Screen / Action | Frontend Route | Backend API | Purpose |
|-----------------|----------------|-------------|---------|
| **Landing** | `/` | — | Public intro, Get Started / Live Demo |
| **Login** | `/login` | `POST /login` | Get JWT token |
| **Login (get role)** | — | `GET /me` | Get user email + role after login |
| **Register** | `/register` | `POST /register` | Create user (DB: `users`) |
| **Dashboard** | `/dashboard` | `GET /api/model-info`, `GET /api/my-predictions` | Cards: model accuracy, version, training status; user's prediction count |
| **Predict Price** | `/predict` | `POST /api/predict`, `POST /api/explain` | ML prediction + SHAP/LIME explanation |
| **History** | `/history` | `GET /api/my-predictions` | List user's past predictions |
| **Chatbot** | `/chatbot` | `POST /chat/chat` | Chat with bot (question + spec) |
| **Profile** | `/profile` | — | Show user from AuthContext (email, role) |
| **AI Models** | `/models` | `GET /api/model-info` | Model details, accuracy chart, versions table |
| **Admin** | `/admin` | `GET /admin/stats`, `GET /api/model-info`, `POST /api/train` | User count, prediction count, retrain model |

---

## 3. Database ↔ Backend

| Table | Used By API | Purpose |
|-------|-------------|---------|
| **users** | `/register`, `/login`, `/me`, `/admin/stats` | Store user (name, email, password_hash, role) |
| **mobile_specs** | `POST /api/predict`, `GET /api/my-predictions`, `/admin/stats` | Store each prediction (specs + predicted_price + confidence + user_id) |
| **training_data** | `POST /api/predict` (internal), ML service | Append rows for auto-training; CSV sync |
| **model_versions** | `GET /api/model-info`, `GET /admin/stats`, `POST /api/train` | Store each trained model (algorithm, accuracy, trained_on, status) |

---

## 4. ML Prediction Data Flow (Correct & Working)

1. **User submits form** on `/predict` (battery, RAM, memory, camera, etc.).
2. **Frontend** calls `POST /api/predict` with JSON body (spec).
3. **Backend**:
   - `model_manager.predict(features)` → Random Forest + scaler → `price_range` (0–3), `confidence`.
   - Insert row into **mobile_specs** (and optionally `user_id` if logged in).
   - Insert row into **training_data**.
   - Append row to **backend/data/training_data.csv**.
   - If CSV growth exceeds threshold, trigger auto-retrain.
4. **Backend** returns `{ price_range, label, confidence }`.
5. **Frontend** calls `POST /api/explain` with same spec.
6. **Backend** returns SHAP values, feature importance, LIME explanation.
7. **Frontend** shows **Prediction Result** (e.g. HIGH PRICE, 92%, estimated ₹ band) and **Explainable AI** (feature importance chart + LIME text).

So ML prediction is correct end-to-end: form → API → model → DB + CSV → response → UI.

---

## 5. Sidebar & Routes (Portal Screens)

| Sidebar Item | Route | Auth |
|--------------|-------|------|
| Dashboard | `/dashboard` | Logged in |
| Predict Price | `/predict` | Logged in |
| History | `/history` | Logged in |
| Chatbot | `/chatbot` | Logged in |
| Profile | `/profile` | Logged in |
| AI Models | `/models` | Logged in |
| Admin | `/admin` | Admin only |
| Logout | — | Clears token, redirect to `/login` |

---

## 6. Color System (UI)

- **Primary:** #2563EB (Blue)
- **Secondary / Dark:** #0F172A
- **Accent:** #06B6D4 (Cyan)
- **Success:** #22C55E
- **Error:** #EF4444
- **Background:** #0B1120
- **Card:** #111827
- **Text:** #E5E7EB

---

This map ensures the portal screens, user flow, backend APIs, and database are aligned and the ML prediction works correctly end-to-end.
