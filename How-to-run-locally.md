## Copy .env file
 -> Ask one of our creators to send you the .env file and copy it into the backend directory.

## Option 1: Docker
#### 1 Start Backend
```
cd backend
docker compose build
docker compose up
```
#### 2 Start Frontend
```
cd frontend
npm install
npm run dev
```

## Option 2: Virtual Environment (venv)
#### 1 Configure Backend
First we need to install the node project for code validation
```
cd backend/src/agents/code_checker/
npm install
```

Build virtual environment (linux and mac)
```
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Build virtual environment (windows)
```
cd backend
python -m venv venv
source venv/Scripts/activate
pip install -r requirements.txt
```
#### 2 Start Backend
```
cd backend/
./run.sh
```

#### 3 Start Frontend
```
cd frontend
npm install
npm run dev
```