# DeepScan — Deepfake Detection Platform

AI-powered deepfake detection with RNN temporal analysis, 3D facial landmark recognition, and MongoDB vector storage.

## Quick Start

In PowerShell, from the project folder, install the dependencies once and start the production WSGI server:

```powershell
python -m pip install -r requirements.txt
python serve.py
```

Alternatively, use the npm scripts: `npm run setup` followed by `npm start`.

The server listens on `http://127.0.0.1:5000`. Open that address in your browser.

## MongoDB Setup

1. Copy `.env.example` to `.env` in the project folder
2. Paste your MongoDB Atlas connection string into `MONGODB_URI`
3. Optional: change `MONGODB_DB_NAME` and `MONGODB_COLLECTION`
4. Start the server with `python serve.py`.

If `MONGODB_URI` is missing or invalid, the app still runs but falls back to in-memory storage. In the UI you will see `API Online (Memory)` instead of `API + Mongo Online`.

## Project Structure

```
deepscan/
├── app.py              ← Flask server
├── index.html          ← Frontend page
├── style.css           ← All styles
├── app.js              ← All frontend JS + API calls
├── requirements.txt    ← Python dependencies
├── package.json        ← NPM scripts
└── vectors/            ← SVG vector assets
    ├── logo.svg
    ├── neural-network.svg
    ├── face-landmarks.svg
    └── shield-check.svg
```

## NPM Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start the Waitress production WSGI server |
| `npm run dev` | Start Flask's development server with debug mode |
| `npm run setup` | Install Python dependencies |

## Using a Different Port

To use a different port in PowerShell:

```powershell
$env:PORT = "8080"
python serve.py
```

Then open `http://127.0.0.1:8080` in your browser.

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Serves index.html |
| `/style.css` | GET | Serves CSS |
| `/app.js` | GET | Serves JavaScript |
| `/api/analyze` | POST | Run deepfake detection |
| `/api/history` | GET | Last 20 results (JSON) |
| `/api/stats` | GET | Aggregate stats (JSON) |

## Troubleshooting

### Port already in use

Choose another port using the `PORT` environment variable as shown above.

Open `http://127.0.0.1:5000` in your browser after starting the server.
