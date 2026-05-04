# P-VCD: Video Copyright Detection Using Metric Space Approach

P-VCD is a content-based video copy detection system that identifies potential copyright infringement by comparing query videos against a database of registered reference videos. It leverages a **metric space approach** with **Pivot Tables (LAESA)** for efficient similarity search, extracting robust spatio-temporal and edge histogram features from video segments to detect copied content — even under transformations like re-encoding, cropping, or scaling.

---

## ✨ Features

- **Reference Video Registration** — Upload and index reference videos into a searchable database.
- **Copy Detection Query** — Upload a suspect video to check if any segments match registered references.
- **Robust Feature Extraction** — Extracts edge histogram and spatio-temporal descriptors from video segments.
- **Efficient Similarity Search** — Uses a Pivot Table-based metric space search (LAESA) for fast nearest-neighbor lookup.
- **Copy Localization** — Chains segment-level matches to pinpoint the exact copied portions in both query and reference videos.
- **Asynchronous Processing** — Background job processing with real-time status polling from the UI.
- **Web-Based Interface** — Clean, modern frontend for managing the database and submitting queries.

---

## 🏗️ Project Structure

```
pvcd-video-copyright/
├── engine/                        # Python processing engine
│   ├── pipeline.py                # Main entry point & CLI for the engine
│   ├── preprocessor.py            # Video decoding & frame extraction (OpenCV)
│   ├── segmenter.py               # Splits frames into fixed-duration segments
│   ├── feature_extractor.py       # Edge histogram & spatio-temporal feature extraction
│   ├── similarity_search.py       # LAESA / Pivot Table nearest-neighbor search
│   └── copy_localizer.py          # Match chaining & copy localization logic
├── server/
│   └── index.js                   # Node.js Express API server & job manager
├── public/
│   ├── index.html                 # Frontend HTML
│   ├── style.css                  # Frontend styles
│   └── app.js                     # Frontend logic (vanilla JS)
├── data/
│   ├── uploads/                   # Uploaded video files (auto-created)
│   └── database.json              # JSON database of registered descriptors
├── package.json                   # Node.js dependencies & scripts
├── package-lock.json
├── requirements.txt               # Python dependencies
└── README.md
```

---

## 🔧 Prerequisites

| Dependency   | Version  |
|--------------|----------|
| Python       | 3.8+     |
| Node.js      | 14+      |
| npm          | 6+       |

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd pvcd-video-copyright
```

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```

Key Python packages:
- `opencv-python` — Video decoding and frame processing
- `numpy` — Numerical computation
- `scipy` — Distance metrics and spatial algorithms
- `librosa` — Audio feature extraction
- `soundfile` — Audio I/O

### 3. Install Node.js Dependencies

```bash
npm install
```

Key Node packages:
- `express` — HTTP server framework
- `multer` — Multipart file upload handling
- `cors` — Cross-origin resource sharing
- `uuid` — Unique ID generation for jobs and videos

---

## ▶️ Usage

### Start the Server

```bash
npm start
# or
npm run dev
```

The server starts on **http://localhost:3000** by default.

### Workflow

1. **Register Reference Videos**
   Navigate to the registration section in the web UI and upload one or more reference videos. The system will extract features and store them in the database.

2. **Query for Copies**
   Upload a suspect video through the query section. The engine will compare its features against all registered references and report any detected copies, including confidence scores and localized timestamps.

3. **Manage Database**
   View registered video statistics or clear the database through the UI or the API.

---

## 📡 API Reference

| Method   | Endpoint              | Description                                      |
|----------|-----------------------|--------------------------------------------------|
| `POST`   | `/api/register`       | Register a reference video (`multipart/form-data`, key: `video`) |
| `POST`   | `/api/query`          | Query a video for copyright matches (`multipart/form-data`, key: `video`) |
| `GET`    | `/api/job/:jobId`     | Poll the status of a background processing job   |
| `GET`    | `/api/database`       | Retrieve database statistics and registered videos |
| `DELETE` | `/api/database`       | Clear all reference data from the database        |

**Note:** Registration and query endpoints return a `jobId` immediately. Poll `/api/job/:jobId` for results.

---

## ⚙️ How It Works

```
Upload → Preprocess → Segment → Extract Features → Similarity Search → Copy Localization → Results
```

1. **Preprocessing** — Decodes the video, extracts frames, and normalizes resolution.
2. **Segmentation** — Splits the frame sequence into 1-second segments.
3. **Feature Extraction** — Computes edge histogram and spatio-temporal descriptors per segment.
4. **Similarity Search** — Uses LAESA (Linear Approximating and Eliminating Search Algorithm) with pivot tables to efficiently find the k-nearest reference descriptors for each query segment.
5. **Copy Localization** — Chains consecutive segment matches to identify contiguous copied regions, computing confidence scores for each detection.

---

## 🛠️ Technologies

| Layer              | Technology                          |
|--------------------|-------------------------------------|
| Backend Server     | Node.js, Express                    |
| Processing Engine  | Python 3, OpenCV, NumPy, SciPy      |
| Frontend           | HTML5, CSS3, Vanilla JavaScript      |
| File Handling      | Multer (uploads), JSON (database)   |

---

## 📄 License

This project is developed as a Minor Project for academic purposes.

---

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes (`git commit -m 'Add your feature'`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a Pull Request.
