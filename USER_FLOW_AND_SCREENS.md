# Portal, Web Interface & User Flow — Screen Map

This document maps the **portal**, **screens**, and **user flow** so the system is easy to understand and use.

---

## 1. Portal Overview

| Item | Description |
|------|-------------|
| **Name** | Intelligent Mobile Price Range Classification System |
| **URL (frontend)** | `http://localhost:5173` |
| **URL (API)** | `http://localhost:8000` |
| **Purpose** | User enters mobile specs → gets **predicted price range** and **estimated price band (INR)** → can see SHAP/LIME explanation and use chatbot. |

---

## 2. Screens (Pages)

| # | Screen | Route | Who sees it | Purpose |
|---|--------|-------|-------------|---------|
| 1 | **Login** | `/login` | Everyone (guest) | Sign in with email & password to access dashboard. |
| 2 | **Register** | `/register` | Everyone (guest) | Create account (name, email, password). |
| 3 | **Dashboard** | `/` | Logged-in users | **Screens & Features map** (all 4 screens + what each does), spec form, **prediction result (price range + estimated price)**, explainability panel, chatbot. Admin also sees Admin panel here. |
| 4 | **AI Models** | `/models` | Logged-in users | **Model details & graphs:** active algorithm, validation accuracy, bar chart (accuracy by version), doughnut chart (current accuracy), model versions history table. |

---

## 3. User Flow (Step-by-Step)

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────────────────────────┐
│   Guest     │     │  Register   │     │           Dashboard                  │
│  (no login) │────▶│  /register  │────▶│  / (after login)                     │
└─────────────┘     └──────┬──────┘     │  • Enter mobile specs               │
       │                   │            │  • Click "Predict Price Range"       │
       │                   │            │  • See: Price range + Estimated ₹    │
       ▼                   │            │  • See: SHAP & LIME explanation      │
┌─────────────┐            │            │  • Use chatbot (optional)           │
│   Login     │────────────┘            └─────────────────────────────────────┘
│   /login    │
└─────────────┘
```

### 3.1 Detailed flow

1. **Open app** → Browser shows **Login** or **Dashboard** (if already logged in).
2. **Register (new user)** → Go to **Register** → Enter name, email, password → Submit → Redirect to Login (or auto-login).
3. **Login** → Enter email, password → Submit → Redirect to **Dashboard**.
4. **Dashboard — Prediction**
   - Fill **Mobile Specification** form (battery, RAM, memory, resolution, camera, processor, 5G, brand tier).
   - Click **"Predict Price Range"**.
   - Result shows:
     - **Predicted Price Range:** Low / Medium / High / Very High
     - **Estimated price:** e.g. **₹10,000 – ₹20,000** (INR band)
     - **Confidence:** e.g. 92.5%
   - Below that: **SHAP & LIME** explanation (why this price range).
5. **Dashboard — Chatbot (optional)**  
   Ask questions (e.g. “Why high price?”); answers use current specs and model.
6. **AI Models** (nav: “AI Models”) → See **model details**, **accuracy bar chart**, **doughnut chart**, and **model versions table**.
7. **Dashboard — Admin (admin only)**  
   Stats: total users, predictions, model accuracy, model versions.
8. **Logout** → Header “Logout” → Back to Login.

---

## 4. Prediction Result — What the User Sees

After clicking **Predict Price Range**, the user sees:

| Field | Example | Meaning |
|-------|---------|---------|
| **Predicted Price Range** | Medium | Model’s class: Low (0), Medium (1), High (2), Very High (3). |
| **Estimated price** | ₹10,000 – ₹20,000 | Approximate INR band for that range (for user understanding). |
| **Confidence** | 92.5% | Model’s confidence (probability) for that class. |

**Price band reference (approximate):**

- **Low** → ₹5,000 – ₹10,000 (Budget)
- **Medium** → ₹10,000 – ₹20,000 (Mid-range)
- **High** → ₹20,000 – ₹40,000 (Premium)
- **Very High** → ₹40,000+ (Flagship)

---

## 5. Links to All Screens

| Screen | Link (from app) |
|--------|------------------|
| **Dashboard** | Header: “Dashboard” (when logged in) → `/` |
| **AI Models** | Header: “AI Models” (when logged in) → `/models` |
| **Login** | Header: “Login” (when guest) → `/login` |
| **Register** | Header: “Register” (when guest) → `/register` |

Direct URLs:

- Dashboard: `http://localhost:5173/`
- AI Models: `http://localhost:5173/models`
- Login: `http://localhost:5173/login`
- Register: `http://localhost:5173/register`

The **AI Models** page also lists these screens at the bottom with short descriptions.

---

## 6. AI Models Screen — Details & Graphs

| Card / Section | Content |
|----------------|---------|
| **Active Model** | Algorithm name (e.g. RandomForestClassifier), validation accuracy %. |
| **Accuracy by Version** | **Bar chart:** X = model version (v1, v2, …), Y = accuracy (%). |
| **Current Model Accuracy** | **Doughnut chart:** green = current accuracy %, grey = remaining. |
| **Model Versions History** | **Table:** ID, Algorithm, Accuracy, Trained On, Status (active/inactive). |

---

## 7. Backend–Frontend Map

| Frontend screen / action | Backend API |
|--------------------------|-------------|
| **Dashboard** – Predict | `POST /api/predict` |
| **Dashboard** – Explain | `POST /api/explain` |
| **Dashboard** – Chatbot | `POST /chat/chat` |
| **Dashboard** – Admin stats (admin) | `GET /admin/stats` |
| **AI Models** (`/models`) | `GET /api/model-info` → active_model_algorithm, active_model_accuracy, model_versions |
| **Login** | `POST /login` |
| **Register** | `POST /register` |

The **AI Models** page shows this mapping at the top (Backend: GET /api/model-info).

---

## 8. Quick Reference — Routes & Main Actions

| Route | Main action |
|-------|-------------|
| `/login` | Sign in |
| `/register` | Create account |
| `/` (Dashboard) | Enter specs → Predict → See **price range + estimated price (INR)** + explanation + chatbot |
| `/models` | View **AI model details, accuracy bar chart, doughnut chart, versions table** |

---

## 9. Side menu (sidebar)

The app has a **left sidebar** on every page:

- **Brand:** “Mobile Price XAI” (links to Dashboard).
- **Screens:** Dashboard, AI Models (when logged in); Login, Register (when guest). Current page is highlighted (active).
- **Footer:** Admin badge (if admin), Logout (when logged in).

This gives one place to move between all screens; backend and frontend are mapped as in §7.
