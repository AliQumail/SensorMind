# SensorMind

**Industrial IoT sensor intelligence platform.** SensorMind shows live sensor values, alarms and a 3D floor view where clicking an asset brings up its live sensor tags. An assistant answers questions from live readings and asset manuals, with citations.

Built with .NET 8, React 19, Three.js and Qdrant. MIT licensed.

![SensorMind: asset tree, 3D floor view with a selected refrigerator, and its live sensor tags](docs/images/phase1-equipment.png)

## How it works

The API reads and validates the plant config, then simulates a reading for every sensor tag every 2 seconds.
The React UI loads the plant structure and history over REST, and receives live readings over Server-Sent Events.

![Architecture: the .NET 8 API feeding the React UI](docs/images/architecture.png)

## Run it

Needs the .NET 8 SDK, Node 20+ and Docker (for PostgreSQL and Qdrant):

```bash
# once: start PostgreSQL and Qdrant in the background
docker compose up -d

# terminal 1: API on http://localhost:5080 (Development: fixed seed, CORS for :5173)
dotnet run --project backend/SensorMind.Api

# terminal 2: UI on http://localhost:5173 (proxies /api to :5080)
cd frontend && npm install && npm run dev
```

**Sign in:** users are stored in PostgreSQL. A `guest` / `guest` user is created on first run, and the login page has a **Login as Guest** button that fills in those credentials.

## License

[MIT](LICENSE)
