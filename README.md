# 🌿 LeafGuard AI

> AI-powered plant leaf disease detection — built for farmers, gardeners, and agriculture students.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-leafguardai.netlify.app-2E7D32?style=for-the-badge&logo=netlify&logoColor=white)](https://leafguardai.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Leaf--Guard--AI-181717?style=for-the-badge&logo=github)](https://github.com/TLILIFIRAS/Leaf-Guard-AI)
[![Made by](https://img.shields.io/badge/Made%20by-Eng.%20Firas%20Tlili-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/firastlili)

---

## 📖 Overview

LeafGuard AI is a mobile-first Progressive Web App (PWA) that identifies plant diseases in real time using a custom-trained AI model. Point your camera at a leaf, and within seconds the app tells you what disease it has, how severe it is, and exactly what to do about it — all without needing an internet connection.

---

## 🎬 Demo

[![LeafGuard AI Demo](https://img.youtube.com/vi/EIP9R03N7TI/maxresdefault.jpg)](https://youtu.be/EIP9R03N7TI)

▶️ **[Watch the full demo on YouTube](https://youtu.be/EIP9R03N7TI)**

---

## ✨ Features

| Feature | Description |
|---|---|
| 📷 **Live Camera Scanning** | Real-time leaf scanning with a guided frame overlay |
| 🖼️ **Gallery Upload** | Analyze existing photos from your device |
| 🤖 **On-Device AI** | ONNX model runs entirely in the browser — no server needed |
| ⚠️ **Severity Assessment** | Low / Medium / High severity rating per detection |
| 💊 **Treatment Plans** | Step-by-step treatment and prevention recommendations |
| 📋 **Scan History** | All scans saved locally with image, label, date, and severity |
| 📚 **Educational Library** | Articles on diseases, prevention, plant care, and seasonal guides |
| 👤 **User Profiles** | Firebase authentication with Google sign-in |
| 🌙 **Dark Mode** | Full light/dark theme support |
| 📱 **PWA** | Installable on Android and iOS, works offline |

---

## 🖥️ App Screens

| Screen | Description |
|---|---|
| `Splash` | Animated launch screen |
| `Onboarding` | First-time user walkthrough |
| `Login / SignUp` | Firebase email & Google authentication |
| `Home` | Dashboard with quick scan, recent history, and health stats |
| `Camera` | Live camera capture and gallery upload with AI inference |
| `Result` | Full detection report — disease, confidence, severity, treatment, causes, prevention |
| `History` | Chronological list of all past scans |
| `DiseaseDetails` | Deep-dive page for any disease |
| `Learn` | Article library with category filters |
| `ArticleDetail` | Full article reader |
| `Profile` | User settings and account management |
| `About` | App info and credits |
| `Privacy Policy / Terms` | Legal pages |

---

## 🏗️ Tech Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| React | 18.3.1 | UI framework |
| TypeScript | — | Type safety |
| Vite | 6.3.5 | Build tool & dev server |
| React Router | 7.13.0 | Client-side routing |
| Tailwind CSS | 4.1.12 | Utility-first styling |
| Radix UI | various | Accessible headless components |
| shadcn/ui | — | Component library built on Radix |
| Material UI | 7.3.5 | Additional UI components & icons |
| Lucide React | 0.487.0 | Icon library |
| Motion | 12.23.24 | Animations |
| ONNX Runtime Web | 1.26.0 | On-device AI inference |
| Firebase | 12.12.1 | Auth & cloud storage |
| Sonner | 2.0.3 | Toast notifications |
| react-hook-form | 7.55.0 | Form state management |

### Backend (optional — for server-side inference)
| Technology | Purpose |
|---|---|
| FastAPI | REST API framework |
| Uvicorn | ASGI server |
| Ultralytics (YOLOv8) | Model inference with `plant.pt` |
| Pillow | Image processing |

### AI Model
- **Architecture**: YOLOv8 object detection
- **Format**: `.pt` (PyTorch) → exported to `.onnx` for browser inference
- **Coverage**: 30+ plant disease classes across tomato, corn, apple, grape, potato, peach, cherry, strawberry, squash, and more

---

## 📁 Project Structure

```
Leaf Guard AI/
├── src/
│   ├── app/
│   │   ├── components/         # Reusable UI components
│   │   │   ├── ui/             # shadcn/ui component library
│   │   │   ├── figma/          # Figma-specific components
│   │   │   ├── Layout.tsx      # Main layout with bottom nav
│   │   │   └── BottomNav.tsx   # Bottom navigation bar
│   │   ├── screens/            # Route-level page components
│   │   ├── data/               # Disease data & articles
│   │   ├── lib/                # Firebase, inference, storage utils
│   │   ├── App.tsx             # Root component
│   │   └── routes.tsx          # React Router config
│   ├── styles/                 # Global CSS, theme variables, fonts
│   └── main.tsx                # App entry point
├── backend/
│   ├── main.py                 # FastAPI server with /predict endpoint
│   ├── plant.pt                # YOLOv8 trained model
│   └── requirements.txt        # Python dependencies
├── public/
│   ├── plant.onnx              # ONNX model for browser inference
│   └── icons/                  # PWA icons (192px, 512px, SVG)
├── landing/
│   └── index.html              # Static landing/marketing page
├── package.json
└── vite.config.ts
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ and **npm**
- **Python** 3.9+ (only if running the backend)

### Frontend (PWA)

```bash
# Clone the repository
git clone https://github.com/TLILIFIRAS/Leaf-Guard-AI.git
cd Leaf-Guard-AI

# Install dependencies
npm install

# Start the development server
npm run dev:frontend
```

The app will be available at `http://localhost:5173`.

### Backend (optional — server-side inference)

```bash
# Install Python dependencies
pip install -r backend/requirements.txt

# Start the FastAPI server
npm run dev:backend
# or directly:
uvicorn backend.main:app --reload --port 8000
```

The API will be available at `http://localhost:8000`.  
Swagger docs at `http://localhost:8000/docs`.

### Run Both Together

```bash
npm run dev
```

This starts the Vite frontend and Uvicorn backend concurrently.

### Production Build

```bash
npm run build
```

Output goes to the `dist/` folder, ready for deployment.

---

## 🤖 AI Model

The app ships with two model formats:

| File | Location | Used by |
|---|---|---|
| `plant.pt` | `backend/` | FastAPI backend (Ultralytics) |
| `plant.onnx` | `public/` | Browser via ONNX Runtime Web |

The browser inference pipeline (`src/app/lib/inference.ts`) loads `plant.onnx` directly — no backend required for the deployed PWA.

---

## 🌐 Deployment

The app is deployed as a static PWA on Netlify:

**🔗 [https://leafguardai.netlify.app/](https://leafguardai.netlify.app/)**

To deploy your own instance:
1. Run `npm run build`
2. Deploy the `dist/` folder to Netlify, Vercel, or GitHub Pages
3. No server configuration needed — the AI runs entirely in the browser

---

## 📄 API Reference

### `POST /predict`

Accepts an image file and returns disease detections.

**Request**
```
Content-Type: multipart/form-data
Body: file (image/jpeg or image/png)
```

**Response**
```json
{
  "detections": [
    {
      "label": "Tomato Late Blight",
      "confidence": 94.3,
      "bbox": [0.12, 0.08, 0.87, 0.91]
    }
  ]
}
```

`bbox` values are normalized `[x1, y1, x2, y2]` coordinates (0–1 range).

---

## 🗺️ Roadmap

- [ ] Multi-leaf detection in a single scan
- [ ] Offline article caching
- [ ] Push notifications for scan reminders
- [ ] Export scan history as PDF report
- [ ] Arabic / French language support
- [ ] Native Android app via Capacitor

---

## 👨‍💻 Author

**Eng. Firas Tlili**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-firastlili-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/firastlili)
[![GitHub](https://img.shields.io/badge/GitHub-TLILIFIRAS-181717?style=flat-square&logo=github)](https://github.com/TLILIFIRAS)

---

## 📜 License

This project is open source. Feel free to fork, star ⭐, and contribute.

---

<p align="center">Made with ❤️ by <a href="https://www.linkedin.com/in/firastlili">Eng. Firas Tlili</a></p>
