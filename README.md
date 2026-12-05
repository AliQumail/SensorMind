# SensorMind

**Industrial IoT sensor intelligence platform.** SensorMind shows live sensor values, alarms and a 3D floor view where clicking an asset brings up its live sensor tags. An assistant answers questions from live readings and asset manuals, with citations.

Built with .NET 8, React 19, Three.js and Qdrant. MIT licensed.

![SensorMind: asset tree, 3D floor view with a selected refrigerator, and its live sensor tags](docs/images/phase1-equipment.png)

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

## How it works

```mermaid
flowchart LR
  subgraph API [".NET 8 API"]
    cfg["plant.json<br/>parse + validate"] --> idx[PlantIndex]
    idx --> sim["SensorSimulationService<br/>(seeded OU walk + events)"]
    sim -->|every 2 s| store[("ISensorStore<br/>24 h ring buffers")]
    sim --> feed[ReadingBroadcaster]
  end
  feed -->|SSE /api/readings/stream| ui
  store -->|GET /api/tags/:id/history| ui
  idx -->|GET /api/plant| ui
  subgraph ui [React + R3F]
    tree[Asset tree] --- scene[3D floor view] --- panel[Sensor panel]
  end
```

- **Plant config** ([format](docs/plant-config.md)): a JSON file with the hierarchy Site → Floor → Asset → Tag. The parser validates it in a single pass and reports every error with a JSON path. The API won't start on an invalid file.
- **Simulation:** each tag follows a mean-reverting random walk around its nominal band. Occasional drifts, spikes and rare alarm excursions are layered on top. The simulator is deterministic for a given seed. History is backfilled at startup, so charts have data straight away.
- **RAG:** at startup the PDFs in `data/manuals` are split per page into overlapping chunks (about 450 words), embedded through OpenRouter and stored in Qdrant with source file, page, document hash and, when the file name names an asset of the plant, manufacturer and model. A document whose hash is already stored is skipped. A question is embedded, the top 5 chunks are retrieved (filtered by the selected asset's manufacturer, widened if nothing matches), and the prompt adds live readings with a 15-minute trend for the relevant assets. The answer streams over SSE, cites excerpts by number, and may ask for a trend graph with a fenced `chart` block that the API validates against the plant's tags. Users get 10 free questions per address per day, or unlimited use with their own key in the `X-OpenRouter-Key` header (not logged or stored).
- **Storage:** a fixed-size ring buffer per tag behind `ISensorStore`, so a historian or TSDB can replace it later.
- **Live data:** Server-Sent Events. Each client gets a bounded buffer, so a slow consumer never blocks the others.
- **UI:** design tokens are CSS variables shared by Tailwind and the Three.js scene, and are WCAG AA checked. Status shows as an emissive tint on assets and as labelled badges in the panels. Warnings pulse slowly in amber and alarms pulse faster in red (3D view, tree, notification bell), with a static ring when reduced motion is on. The right column's sensor and chat sections collapse from their headers and resize with a draggable splitter (mouse or arrow keys, double-click to reset); the layout is remembered per browser.

Design choices and trade-offs are logged in [docs/decisions.md](docs/decisions.md).

## License

[MIT](LICENSE)
