# Sistema de votacions

Aquest projecte està separat en dues carpetes principals:

- `backend/`: servidor WebSocket que guarda els vots
- `frontend/`: aplicació Vue amb la interfície d'usuari

## Estructura

```text
sistema-votacions/
├── backend/
│   ├── index.js
│   ├── package.json
│   ├── package-lock.json
│   ├── votos.json
│   └── node_modules/
├── frontend/
│   ├── src/
│   ├── public/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── node_modules/
├── README.md
└── .gitignore
```

## Executar el projecte

### Docker

```bash
docker compose up --build
```

- Frontend: `http://localhost:8081`
- Backend WebSocket: `ws://localhost:3003`

### Backend

```bash
cd backend
npm install
npm start
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## TODO DOCKER
```
docker compose up --build
o
docker compose up -d
```

## ELECTRON
```
docker compose up -d
$env:ELECTRON_START_URL = "http://localhost:8081"
npx electron .

o 

npm run electron
```

## Notes

- El backend escolta al port 3003.
- El frontend s'executa amb Vite i es comunica amb el backend via WebSocket.
