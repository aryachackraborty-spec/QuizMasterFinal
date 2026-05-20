# QuizMaster Final

QuizMaster Final is a React, Vite, Firebase, and Express powered multiplayer quiz arena. It supports Firebase Authentication, Firestore-backed live room sync, local fallback authentication for development, template quizzes, and Gemini-backed quiz generation when an API key is provided.

## Features

- Email/password and Google sign-in through Firebase Authentication
- Local sandbox authentication fallback when Firebase providers are not enabled
- Multiplayer room creation and joining by room code
- Firestore realtime room sync with REST polling fallback
- Live quiz gameplay with scoring, streaks, bots, reactions, and results
- Built-in quiz templates for offline/local use
- Optional Gemini quiz generation through `GEMINI_API_KEY`

## Tech Stack

- React 19
- TypeScript
- Vite
- Tailwind CSS
- Express
- Firebase Authentication and Firestore
- Google GenAI SDK

## Local Setup

Install dependencies:

```bash
npm install
```

Create a local environment file if you want Gemini-powered quiz generation:

```bash
cp .env.example .env.local
```

Then add your key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Run the app:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## Firebase Setup

The app reads Firebase client configuration from:

```text
firebase-applet-config.json
```

For full cloud authentication, enable these providers in Firebase Console:

- Email/Password
- Google

If those providers are not enabled, the app falls back to local sandbox authentication so the quiz flow can still run during development.

Firestore rules are included in:

```text
firestore.rules
```

## Available Scripts

Run the development server:

```bash
npm run dev
```

Type-check the project:

```bash
npm run lint
```

Build for production:

```bash
npm run build
```

Run the production build:

```bash
npm start
```

## API Health Check

With the server running:

```text
GET http://localhost:3000/api/health
```

Response includes whether Gemini is configured:

```json
{
  "status": "ok",
  "geminiConfigured": false
}
```

## Notes

- `node_modules`, build output, logs, and local environment files are ignored by git.
- Template quizzes work without a Gemini API key.
- Gemini generation automatically falls back to template questions if the key is missing or unavailable.
