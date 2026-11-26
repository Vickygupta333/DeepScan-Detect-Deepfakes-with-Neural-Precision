<div align="center">

<!-- Animated header -->
<img src="https://capsule-render.vercel.app/api?type=waving&height=220&text=DeepScan&fontSize=70&fontAlignY=38&desc=Deepfake%20Detection%20with%20Neural%20Precision&descAlignY=58&color=0:07111f,100:00bfa6&fontColor=ffffff&descColor=89f7dc&animation=twinkling" width="100%" alt="DeepScan animated header" />

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0+-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](#license)

**AI-powered deepfake detection for images and videos**

<sub>RNN temporal analysis · 3D facial landmarks · MongoDB vector storage</sub>

<br>

[![Explore DeepScan](https://img.shields.io/badge/Explore%20DeepScan-00C9A7?style=for-the-badge&logo=github&logoColor=white)](#quick-start)
[![View Architecture](https://img.shields.io/badge/View%20Architecture-7B61FF?style=for-the-badge&logo=diagramsdotnet&logoColor=white)](#how-it-works)

</div>

---

## 🧠 Meet DeepScan

DeepScan analyzes facial structure and temporal patterns to identify AI-generated or manipulated media. It combines spatial landmark confidence, recurrent neural-network frame analysis, and persistent vector embeddings in a polished browser dashboard.

<div align="center">

<img src="vectors/logo.svg" width="150" alt="DeepScan logo" />

</div>

> [!NOTE]
> The current backend provides an interactive demonstration pipeline. MongoDB is optional and the app automatically falls back to in-memory storage.

## ✨ Key Features

<table>
<tr>
<td width="25%" align="center"><img src="vectors/face-landmarks.svg" width="180" alt="Face landmarks"/><br/><b>468 Facial Points</b><br/><sub>Map 3D geometry across each frame</sub></td>
<td width="25%" align="center"><img src="vectors/neural-network.svg" width="180" alt="Neural network"/><br/><b>Bi-LSTM Analysis</b><br/><sub>Inspect patterns across 32 frames</sub></td>
<td width="25%" align="center"><img src="vectors/shield-check.svg" width="180" alt="Shield check"/><br/><b>Clear Verdicts</b><br/><sub>Real, fake, or uncertain confidence</sub></td>
<td width="25%" align="center">🗄️<br/><br/><b>Vector Storage</b><br/><sub>128-dimensional MongoDB embeddings</sub></td>
</tr>
</table>

## 🔄 Detection Pipeline

```mermaid
flowchart LR
    A["📁 Upload Media"] --> B["🎞️ Extract Frames"]
    B --> C["📐 468 3D Landmarks"]
    C --> D["🧠 Bi-LSTM Analysis"]
    D --> E{"Confidence
Score"}
    E -->|Real| F["✅ REAL"]
    E -->|Fake| G["⚠️ FAKE"]
    E -->|Review| H["❓ UNCERTAIN"]
    F --> I["🗄️ 128D Vector"]
    G --> I
    H --> I

    style A fill:#07111f,stroke:#00f5c4,color:#ffffff
    style B fill:#07111f,stroke:#7b5cfa,color:#ffffff
    style C fill:#07111f,stroke:#7b5cfa,color:#ffffff
    style D fill:#07111f,stroke:#ff4d6d,color:#ffffff
    style E fill:#07111f,stroke:#ffb347,color:#ffffff
    style F fill:#07111f,stroke:#00f5c4,color:#00f5c4
    style G fill:#07111f,stroke:#ff4d6d,color:#ff4d6d
    style H fill:#07111f,stroke:#ffb347,color:#ffb347
    style I fill:#07111f,stroke:#00f5c4,color:#ffffff
```

## 🚀 Quick Start

### Option 1 — Python

```powershell
python -m pip install -r requirements.txt
python serve.py
```

### Option 2 — npm

```powershell
npm run setup
npm start
```

Open **http://127.0.0.1:5000** in your browser.

> [!TIP]
> Try a **Real**, **GAN Fake**, or **Ambiguous** sample without uploading a file.

## 🛠️ MongoDB Setup

1. Copy `.env.example` to `.env`.
2. Paste your MongoDB Atlas connection string into `MONGODB_URI`.
3. Optionally change `MONGODB_DB_NAME` or `MONGODB_COLLECTION`.
4. Start the server.

```dotenv
MONGODB_URI=mongodb+srv://username:password@cluster.example.mongodb.net
MONGODB_DB_NAME=deepscan
MONGODB_COLLECTION=analyses
```

If MongoDB is unavailable, DeepScan continues with in-memory storage and reports **API Online (Memory)**.

## 🧩 Project Structure

```text
.
├── app.py          # Flask API, analysis generation, MongoDB integration
├── serve.py        # Waitress production server
├── index.html      # Dashboard and detection interface
├── app.js          # Upload, animation, API, and results logic
├── style.css       # Visual design and motion effects
├── package.json    # npm setup and server shortcuts
├── requirements.txt# Python dependencies
├── .env.example    # MongoDB configuration template
└── vectors/
    ├── logo.svg
    ├── neural-network.svg
    ├── face-landmarks.svg
    └── shield-check.svg
```

## 🌐 API

| Endpoint | Method | Purpose |
|---|---:|---|
| `/` | `GET` | Serve the DeepScan dashboard |
| `/style.css` | `GET` | Serve application styles |
| `/app.js` | `GET` | Serve browser logic |
| `/api/analyze` | `POST` | Analyze an upload or sample |
| `/api/history` | `GET` | Retrieve the latest analyses |
| `/api/stats` | `GET` | Get aggregate database statistics |

## 🧰 Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Waitress](https://img.shields.io/badge/Waitress-3.0+-2F6DB2?style=flat-square)

</div>

## ⚙️ Custom Port

```powershell
$env:PORT = "8080"
python serve.py
```

Then visit **http://127.0.0.1:8080**.

## 🔧 Troubleshooting

### Port already in use

Set a different `PORT` as shown above. Confirm the value printed by `serve.py` before opening the app.

### MongoDB connection fails

Verify the Atlas URI, network access, database credentials, and environment variable names. DeepScan will remain usable through memory fallback.

## 🤝 Contributing

Contributions are welcome:

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes.
4. Open a pull request with screenshots or test steps.

## 📄 License

MIT License — see the repository license file once added.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:07111f,100:00bfa6" width="100%" alt="Footer" />

**Built to make synthetic media easier to recognize.**

</div>
