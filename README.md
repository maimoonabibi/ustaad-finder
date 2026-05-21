# ustaad-finder
Ustaad Finder 🔧⚡❄️
AI-Powered Local Service Provider Matching App
Hackathon Build · Islamabad, Pakistan

What It Does
Ustaad Finder helps users find trusted local service providers (plumbers, electricians, AC technicians, carpenters, painters, cleaners) through a conversational AI interface. User types their problem in English, Roman Urdu, or اردو — AI finds, ranks, and explains the best match.

Architecture Overview
User (React Native App)
        ↓
  Chat Interface
        ↓
  POST /chat endpoint
        ↓
  Vertex AI Agent Builder + Gemini
        ↓
  Intent Extraction → Provider Discovery → Ranking → Response
        ↓
  Structured JSON returned to frontend
        ↓
  Provider Cards + Booking Flow rendered

Tech Stack
LayerTechnologyFrontendReact Native (Expo)AI BackendGoogle Vertex AI Agent BuilderLLMGeminiDeploymentRender / Railway (backend)DistributionExpo Go

AI Agent Pipeline
Step 1 — Language Detection
Detects English, Roman Urdu, or Urdu script. Processes in bilingual mode.
Step 2 — Intent Classification
Extracts service type (electrical/plumbing/AC etc.), urgency level, and location context from natural language.
Step 3 — Provider Retrieval
Queries provider database within 5km radius matching detected service type.
Step 4 — Ranking Model
Scores each provider:
match_score = 0.4 × rating + 0.3 × proximity + 0.3 × trust
Step 5 — Response Generation
Returns structured JSON with top 3 providers, AI-generated reason strings in Roman Urdu, and full agent trace.

Features

Multilingual input: English, Roman Urdu, اردو
AI match score with transparent reasoning
Trust breakdown: punctuality, pricing, cleanliness
Price fairness indicator: Sasta / Theek / Mehnga
Urgency detection with ⚡ badge
Language detection with 🇵🇰 badge
Agent trace panel showing all AI reasoning steps
Full booking flow with generated booking ID
Real-time status timeline: Pending → Confirmed → En Route → Done
Bottom tab navigation: Home, Bookings, Saved, Chat, Profile
Service category tiles for quick access
Booking history tracking
Safe area support for all Android devices


API
Endpoint: POST /chat
Request:
json{
  "message": "bijli ka masla hai",
  "session_id": "session1"
}
Response:
json{
  "action": "show_providers",
  "providers": [...],
  "booking": null,
  "meta": {
    "urgency": "high",
    "language": "roman"
  },
  "agent_trace": [...]
}
Fallback: App uses smart keyword-based mock data if backend unavailable. Demo never breaks.

Mock Data
Smart mock detects service from keywords:
KeywordsServicebijli, electric, wiring, fan, switchElectricianpaani, pipe, leak, toilet, geyserPlumberac, cool, compressor, gas fillAC Techwood, furniture, door, almariCarpenterpaint, colour, wallPainterclean, saaf, washCleaning

Project Structure
ustaad-finder-app/
├── App.js          ← entire frontend (single file)
├── app.json        ← Expo config
├── package.json    ← dependencies
└── assets/         ← icons, splash

How To Run
bashcd ustaad-finder-app
npm install
npx expo start
Scan QR code with Expo Go on Android.

Team
Built for Hackathon 2025
Frontend: React Native + Expo
Backend:python+ Fast API
