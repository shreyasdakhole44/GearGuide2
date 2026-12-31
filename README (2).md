<div align="center">

<img src="docs/logo.svg" alt="Gear Guide" width="420" />

### Spot machine failures before they stop your factory

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-Delta_Lake_%2B_MLflow-FF3621?logo=databricks&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

Submitted to the **STACK TRACE Zone Open Source Challenge**, .NET Conf Amravati co-hosted with DevConf Amravati. Individual entry by **Shreyas Prakash Dakhole**.

## 🎯 Problem

Unexpected machine breakdowns stop production and are costly to repair. Maintenance teams need an early warning and a plain explanation of what to check.

## ✨ Features

- 🤖 **Sentinel AI Command Center:** failure probability from a Random Forest and a PyTorch neural network, combined with safety rules.
- 💬 **AI explanations:** root cause and maintenance briefings from Llama 3.3 70B on Groq.
- 📄 **Reports and log search:** PDF reports, PDF log upload and FAISS similarity search.
- 🏭 **VajraNet inventory:** 3D machine floor, machine registration, warranty tracking and telemetry.
- 🧱 **Databricks pipeline:** sensor data in Delta Lake, experiments in MLflow.

> ℹ️ Sensor and training data are synthetic, for demonstration.

## 📸 Screenshots

![Landing page](docs/landing.png)

| Sign in | Company registration |
|---|---|
| ![Login](docs/login.png) | ![Register](docs/register.png) |

## ⚙️ Architecture

```mermaid
flowchart LR
  U[👷 User] --> F[React + Vite] --> B[Node / Express] --> A[FastAPI AI service]
  B --> M[(MongoDB)]
  A --> R[RF + PyTorch] 
  A --> V[(FAISS)]
  A --> G[Groq API]
  subgraph DB[Databricks - separate training pipeline]
    S[Synthetic sensor data] --> D[(Delta table)] --> T[Random Forest] --> L[MLflow]
  end
```

## 🧱 Databricks integration

Notebook: [`databricks/train_on_databricks.py`](databricks/train_on_databricks.py)

1. Generates sensor data and saves it as a **Delta Lake** table.
2. Reads the table back and trains a Random Forest.
3. Logs parameters, metrics and the model with **MLflow**.

**Run it:** import the file into your Databricks workspace, attach compute and choose *Run all*. Change `TABLE` if your catalog or schema differs.

The web app does not yet load the model from Databricks.

<!-- After YOUR run, upload the two screenshots to docs/ and delete these comment markers.
**Proof:**
![Delta table](docs/databricks-delta-table.png)
![MLflow run](docs/databricks-mlflow-run.png)
-->

## 🛠️ Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS, Framer Motion, Three.js, Recharts |
| Backend | Node.js, Express, MongoDB, FastAPI |
| AI/ML | scikit-learn, PyTorch, FAISS, Sentence-Transformers, Groq |
| Data platform | Databricks, Delta Lake, MLflow |

## 📁 Project structure

```
frontend/      React app
backend/       Express API and MongoDB models
ai_service/    FastAPI, models, reports, vector search
ml_pipeline/   Experimental ML modules
databricks/    Training notebook
docs/          Logo and screenshots
```

## 🚀 Setup

Requires Node.js 20.19+ or 22.12+, Python 3.10+, MongoDB and a Groq API key.

```bash
git clone https://github.com/shreyasdakhole44/GearGuide2.git
cd GearGuide2
```

**AI service** (port 8000)

```bash
cd ai_service
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python train_model.py            # first run only
python main.py
```

`ai_service/.env`: `GROQ_API_KEY=your_key_here`

**Backend** (new terminal, port 5000)

```bash
cd backend
npm install
node server.js
```

`backend/.env`:

```env
MONGO_URI=mongodb://127.0.0.1:27017/gearguide
JWT_SECRET=choose_a_long_random_string
AI_SERVICE_URL=http://127.0.0.1:8000
PORT=5000
```

**Frontend** (new terminal)

```bash
cd frontend
npm install
npm run dev
```

`frontend/.env`: `VITE_API_URL=http://localhost:5000`

## 🔗 Demo

Demo link: _add your live or video URL here_

## 📄 License

Released under the [MIT License](LICENSE).
