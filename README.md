# RedPen Studio — Batch Handwritten Essay Marker

Single-page web app for teachers to batch scan and grade handwritten English essays using **Gemini 4 Hydrogen** (`gemini-4-hydrogen`), **Gemini 4 Neon / Carbon**, or **OpenAI GPT-4o / GPT-4.1**.

**Live App (GitHub Pages):** https://siuman1120-design.github.io/redpen-essay-marker/

## Features
- **Batch Upload**: Drag and drop multiple scanned essay photos (JPG/PNG/WebP) or a multi-page PDF.
- **On-Image Color Highlights**:
  - **Red (Grammar / Vocab)**: Grammar, tense, SVA, spelling, and word choice fixes.
  - **Blue (Logic / Contradiction)**: Highlights contradictions across paragraphs, weak evidence, and off-topic claims with English guiding questions or direct callouts.
  - **Teal (Structure / Flow)**: Topic sentences, transitions, and thesis-conclusion alignment.
- **True Copy Hand-Copy Mode (精簡手抄模式)**: Ultra-concise English margin notes with copy checkboxes and progress tracking so you can transcribe feedback rapidly onto students' original papers.
- **Privacy-First**: 100% client-side. Your API key stays in your browser's `localStorage`, and student scans are sent directly from your browser to Google Gemini / OpenAI without any backend server.
- **Export Annotated PNG**: Save or print the essay scan alongside all numbered highlights and English margin notes.

## Quick Start
1. Open the app in Chrome or Safari (Desktop or iPad — tap **Share → Add to Home Screen** on iPad to use it like a native app).
2. Click **① 設定 API Key** and paste your Gemini API key from [Google AI Studio](https://aistudio.google.com) (default model: `gemini-4-hydrogen`).
3. Click **② 上傳作文相** to upload student essay scans.
4. Click **③ 開始 AI 改文** to mark all uploaded pages automatically.
