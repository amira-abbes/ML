# Bad Debts ML Agent Dashboard

Repository du module Bad Debts :

- Pipeline Machine Learning : fusion, audit qualite, clustering, scoring et export `clients_segmented.csv`.
- Backend FastAPI : API Bad Debts, import PostgreSQL, rapports, agent decisionnel LangGraph.
- Frontend React/Vite : dashboard global, page clients, imports, rapports et analyse client.

## Structure

```txt
backend/            API FastAPI, services, agent, schemas et routes
frontend/           Dashboard React/Vite
machine_learning/   Notebook, scripts, donnees et rapports ML
```

## Lancement Backend

```powershell
cd backend
python -m venv venv
.\venv\Scripts\pip install -r requirements.txt
Copy-Item .env.example .env
.\venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Modifier `backend/.env` avec la vraie connexion PostgreSQL.

## Lancement Frontend

```powershell
cd frontend
npm install
Copy-Item .env.example .env
npm run dev
```

Ouvrir :

```txt
http://localhost:5173/dashboard/bad-debts/overview
```

## Pipeline ML Manuel

Depuis `machine_learning` :

```powershell
python scripts/00_check_datasets.py
python scripts/01_build_merged_dataset.py
python scripts/02_data_quality_audit.py
```

Puis executer le notebook :

```txt
notebooks/ml_clustering_baddebts.ipynb
```

Validation et import PostgreSQL :

```powershell
python scripts/03_validate_clients_segmented.py
python scripts/import_ml_clients.py
```

## Import Depuis Le Dashboard

La page `dashboard/bad-debts/imports` permet :

- fichier brut SOS CSV/XLSX : fusion + segmentation ML + import PostgreSQL
- fichier deja segmente `clients_segmented.csv` : controle qualite + import PostgreSQL

Le backend contient un fallback si `jupyter nbconvert` n'est pas disponible : il execute directement les cellules Python du notebook en mode non graphique.
