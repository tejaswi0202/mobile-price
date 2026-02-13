## Intelligent Mobile Price Range Classification System

Full-stack, 2026-ready project with auto-learning ML, Explainable AI (SHAP + LIME),
chatbot interface, JWT auth, and MySQL persistence.

**Portal, screens & user flow:** see [USER_FLOW_AND_SCREENS.md](USER_FLOW_AND_SCREENS.md) for a clear map of the web interface, all screens, and user flow (including how prediction and price display work).

### 1. Folder Structure

- `backend/` – FastAPI app, ML pipeline, auto-training and explainability  
- `frontend/` – React + Vite modern UI (login/register, dashboard, chatbot, admin)  
- `database/schema.sql` – MySQL DDL for all tables  

Key backend modules:

- `app/main.py` – FastAPI application factory, CORS, router wiring  
- `app/models.py` – SQLAlchemy ORM models (`users`, `mobile_specs`, `model_versions`, `training_data`)  
- `app/schemas.py` – Pydantic request/response schemas  
- `app/auth.py` – JWT auth, password hashing, role guard  
- `app/ml_service.py` – Random Forest training, CSV auto-update, SHAP + LIME explainability  
- `app/routers/` – `auth_routes`, `predict_routes`, `admin_routes`, `chat_routes`  

### 2. Backend Setup (FastAPI + ML)

1. Create and configure MySQL:

```bash
mysql -u root -p < database/schema.sql
```

2. Create virtual environment and install dependencies:

```bash
cd backend

pip install -r requirements.txt
```

3. Set environment variables (PowerShell example):

```bash
$env:DB_URL="mysql+mysqlconnector://root:password@localhost:3306/mobile_price_db"
$env:JWT_SECRET_KEY="your-very-strong-secret"
```

4. Run backend server:

```bash
python run_server.py
```

First run will:

- Generate synthetic `training_data.csv` with 200+ rows (realistic ranges)  
- Train Random Forest, save `models/rf_model.pkl` and `models/scaler.pkl`  
- Initialize SHAP + LIME explainability engine  

**Rebuild the model (retrain from `data/training_data.csv`):**

```bash
cd backend
python train_model.py
```

This overwrites `models/rf_model.pkl` and `models/scaler.pkl` and prints validation accuracy. You can also trigger retrain via `POST /train` when the API is running.

### 3. Frontend Setup (React + Vite)

1. Install dependencies:

```bash
cd frontend
npm install
```

2. Start dev server:

```bash
npm run dev
```

The UI is available at `http://localhost:5173` and communicates with FastAPI at `http://localhost:8000`.

### 4. Main Features & Flow

- **Auth**: `/register`, `/login` using JWT, role stored as `user` / `admin` in DB.  
- **Prediction**: `/api/predict`  
  - Takes mobile specs (battery, RAM, memory, camera, resolution, cores, 5G, brand tier).  
  - Returns price range (0–3), label (Low/Medium/High/Very High), confidence %.  
  - Stores prediction in `mobile_specs` and also appends to `training_data` table and CSV.  
- **Explainability**: `/api/explain`  
  - Uses SHAP + LIME to return feature contributions and readable explanation lines.  
- **Auto-Learning**:  
  - `ml_service` appends each prediction into `data/training_data.csv`.  
  - When new rows exceed threshold (50), automatic retraining is triggered.  
  - Latest accuracy is written to meta JSON and `model_versions` table (on manual `/api/train`).  
- **Chatbot**: `/chat/chat`  
  - Rule + ML-based advisor answering questions like “why high price?” or “what to upgrade?”.  
- **Admin Dashboard**: `/admin/stats`  
  - Total users, predictions, active model accuracy and algorithm, model versions list.

### 5. React UI Screens

- **Login / Register** – Glassmorphism cards, responsive, JWT token stored in `localStorage`.  
- **Dashboard** – Hero banner + metrics, main spec form, prediction result, explanation charts.  
- **Explainable AI Panel** – SHAP bar chart and feature-importance chart via Chart.js.  
- **Chatbot Window** – Text box + conversational answer bubble using chatbot endpoint.  
- **Admin Panel** – Shows analytics, accuracy, and model version table (visible for admin role).  

### 6. How Auto-Training & CSV Work

- Initial synthetic dataset (\>50 rows) is generated to bootstrap model training.  
- Every prediction request:  
  - Saves features + predicted `price_range` into MySQL `training_data`.  
  - Appends the same row into `data/training_data.csv`.  
  - Checks CSV row count vs last trained rows; if threshold exceeded, retrains model.  
- Retraining recomputes accuracy (typically \>96% on generated data) and refreshes `.pkl` models.

### 7. Viva & Future Extensions

- Replace synthetic CSV with actual Kaggle + Flipkart mobile datasets (same columns).  
- Add SVM (RBF) model variant and toggle in `ml_service`.  
- Deploy FastAPI + React to cloud (e.g., AWS / Azure) and connect to managed MySQL.  
- Build native mobile app UI consuming the same REST APIs.

