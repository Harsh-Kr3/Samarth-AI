# Samarth AI

A multilingual web app that helps blind and visually impaired users understand their surroundings and read text, using the camera, voice and Google's Gemini API.

## Features

- **Scan surroundings:** describes what the camera sees, including object positions and distance.
- **Read text:** reads text from the camera or an uploaded image.
- **Voice control:** say "Samarth, I need help" and move around the app by voice.
- **Languages:** English, Hindi, Bengali, Tamil, Telugu and Marathi.

## Tech stack

- React 19 and Vite
- Google Gemini API
- Web Speech API (speech recognition and speech synthesis)

## Getting started

You need Node.js (20.19+ or 22.12+) and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/Harsh-Kr3/Samarth-AI.git
cd Samarth-AI
npm install
```

Create a file named `.env` in the project root:

```
VITE_GEMINI_API_KEY=your_key_here
```

Start the app:

```bash
npm run dev
```

Open the address shown in the terminal and allow camera and microphone access. Voice recognition works best in Chrome.

## Limitations

- The API key is used in the browser, so anyone using a deployed copy can see it. Use this setup for local testing only.
- The voice assistant's conversational replies run in demo mode, as there is no in-app field for an API key yet.

## Roadmap

- Move Gemini calls behind the Express server (`server.js`)
- Add ISL translator, AAC board and WCAG auditor modules to the app
