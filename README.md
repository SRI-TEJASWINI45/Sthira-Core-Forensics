# Sthira.AI — AI-Based Fake Identity & Document Screening Platform (SIH26188)

Developed for the **Ministry of Home Affairs (MHA)**, **Sthira.AI** is an enterprise cyber-forensics platform designed to automate identity document screening, detect tampering/forgery, and mitigate border security risks.

---

## 🌟 Key Features

1. **Live Screening Room**: Dropzone uploading with visual image overlay canvas showing precise bounding-box detection over tampered fields (e.g., swapped photos or altered birth dates).
2. **Dual-Stream Analysis**:
   - **Pixel Forensics**: Error Level Analysis (ELA), JPEG Ghost Detection, Noise Consistency.
   - **Text Layer Verification**: ICAO 9303 MRZ Checksums, Font Family Kerning Matches, Interpolated Boundaries.
3. **Accurate Tampering Reasoning**: Provides explicit breakdown explaining *why* a document is flagged along with percentage risk/confidence scores.
4. **Batch Forensic Vault**: Persistent storage of past scan history using local state storage.
5. **Local Fraud Registers**: Cross-referencing against blacklisted passport numbers and high-risk regional patterns.
6. **Gemini 3.1 Pro Multimodal Engine**: Optional integration with Gemini Vision for dynamic live reasoning.

---

## 🚀 Quickstart Guide

### 1. Extract & Navigate
Unzip `sthira-ai-platform.zip` and move into the project directory:
```bash
cd sthira-ai
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Set Up Environment Variables (Optional)
Copy `.env.example` to `.env` and add your Gemini API Key if using live multimodal analysis:
```bash
cp .env.example .env
```

### 4. Run Development Server
```bash
npm run dev
```

The application will be live at `http://localhost:5173`.

---

## 📁 Repository Structure

```
sthira-ai/
├── src/
│   ├── App.jsx            # Main Cyber Forensics Dashboard
│   ├── geminiService.js   # Gemini 3.1 Pro Vision Engine Integration
│   ├── main.jsx           # Application Entry Point
│   └── index.css          # Tailwind CSS Configuration
├── public/
├── .env.example           # Environment template
├── index.html             # HTML Root
├── package.json           # Dependencies and scripts
├── tailwind.config.js     # Tailwind Styling Rules
├── vite.config.js         # Vite Build Configuration
└── README.md              # Documentation
```
