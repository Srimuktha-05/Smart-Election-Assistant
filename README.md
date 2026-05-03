# 🗳️ Smart Election Assistant

> **AI-powered assistant for Indian elections** — Built with React, FastAPI, Google Gemini, and Google Maps.

A production-ready, hackathon-level web application that helps citizens understand the election process, check eligibility, find polling stations, and get personalized voting guidance through an intelligent AI chatbot.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 💬 **AI Chat** | ChatGPT-style interface powered by Google Gemini |
| 🧭 **Decision Flow** | Interactive step-by-step voter eligibility & registration guide |
| 📋 **Election Process** | 6-step visual guide from registration to results |
| 📅 **Timeline Tracker** | Color-coded election phase timeline |
| 📍 **Polling Station Finder** | Google Maps integration with geolocation |
| 🌐 **Multi-Language** | English + Hindi support |
| 🌙 **Dark/Light Mode** | Premium glassmorphism UI with toggle |
| 🎙️ **Voice Input** | Speech-to-text for hands-free queries |
| 💾 **Session Memory** | Persistent conversation history (SQLite) |
| 🛡️ **Fallback Logic** | Rule-based responses when AI is unavailable |

---

## 🏗️ Architecture

```
Smart Election Assistant/
├── backend/                    # FastAPI Python backend
│   ├── main.py                 # App entry point
│   ├── config.py               # Environment configuration
│   ├── routers/
│   │   ├── chat.py             # Chat & decision flow API
│   │   └── election.py         # Election data API
│   ├── services/
│   │   ├── gemini_service.py   # Google Gemini AI integration
│   │   ├── decision_engine.py  # Rule-based decision tree
│   │   └── session_store.py    # SQLite session management
│   ├── data/
│   │   └── election_data.py    # Election content (EN/HI)
│   ├── requirements.txt
│   └── .env.example
├── frontend/                   # React + Vite + Tailwind
│   ├── src/
│   │   ├── App.jsx             # Main app shell
│   │   ├── index.css           # Global styles & animations
│   │   ├── components/
│   │   │   ├── ChatInterface.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── ElectionProcess.jsx
│   │   │   ├── TimelineTracker.jsx
│   │   │   ├── PollingStationFinder.jsx
│   │   │   └── DecisionFlow.jsx
│   │   └── utils/
│   │       ├── api.js          # Backend API client
│   │       └── i18n.jsx        # Internationalization
│   └── index.html
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites
- **Python 3.10+** — [Download](https://python.org)
- **Node.js 18+** — [Download](https://nodejs.org)
- **Google Gemini API Key** — [Get one free](https://aistudio.google.com/app/apikey)
- **Google Maps API Key** *(optional)* — [Cloud Console](https://console.cloud.google.com)

### 1. Clone & Setup Backend

```bash
# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux

# Install dependencies
pip install -r requirements.txt

# Configure environment
copy .env.example .env       # Windows
# cp .env.example .env       # Mac/Linux

# Edit .env and add your API keys
notepad .env
```

### 2. Add API Keys

Edit `backend/.env`:
```env
GEMINI_API_KEY=your_actual_gemini_api_key
GOOGLE_MAPS_API_KEY=your_actual_maps_key    # Optional
```

### 3. Start Backend

```bash
cd backend
uvicorn main:app --reload --port 8000
```
Backend runs at: **http://localhost:8000**
API docs at: **http://localhost:8000/docs**

### 4. Start Frontend

```bash
# In a new terminal
cd frontend
npm install    # First time only
npm run dev
```
Frontend runs at: **http://localhost:5173**

---

## 🔑 API Keys Setup

### Google Gemini API (Required for AI Chat)
1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Click **"Create API Key"**
3. Copy the key and add to `backend/.env`

### Google Maps API (Optional, for Polling Station Finder)
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project or select existing
3. Enable **Maps JavaScript API** and **Places API**
4. Create credentials → API Key
5. Add to `backend/.env`

---

## 🎨 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, Tailwind CSS 3 |
| Backend | FastAPI, Python 3.10+ |
| AI | Google Gemini 1.5 Flash |
| Database | SQLite (via aiosqlite) |
| Maps | Google Maps JavaScript API |
| Styling | Glassmorphism, CSS animations |

---

## 📱 Screenshots

The app features:
- **Dark mode** with glassmorphism cards and gradient accents
- **ChatGPT-style** chat with typing indicators and markdown rendering
- **Interactive decision flow** for voter guidance
- **Animated timeline** with phase status indicators
- **Responsive design** for mobile and desktop

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing`)
5. Open a Pull Request

---

## 📄 License

This project is built for educational and hackathon purposes. Feel free to use and modify.

---

**Built with ❤️ for Indian Democracy 🇮🇳**
