# MATAR BASH 👑

**Abokiyar Hirarka, Mai Barkwanci da Hikimar Hausa.**  
Project owner: Bash Editor.

A mobile-first Hausa AI companion starter with:
- Hausa-first text chat and Comedy Mode.
- Server-side AI provider integration (OpenAI-compatible API).
- Browser speech input (where supported).
- Browser text-to-speech output (voice availability varies by device).
- Local conversation history and privacy controls.
- Installable PWA shell for Android.

## Important honest limitations

This is a working starter application, not a deployed public service. It does not include a photorealistic talking-head avatar or guaranteed native Hausa voice. The animated CSS avatar is a temporary animated interface element, not a real human video. Browser speech recognition and Hausa speech voices vary by Android/browser/device. For a high-quality synchronized talking avatar and reliable Hausa voice, integrate a dedicated streaming speech provider and real-time avatar/video service after choosing a provider and checking its price and Hausa support.

## Requirements

- Node.js 18 or newer.
- An API key from an OpenAI-compatible AI provider. Example: Groq; free allowance and model availability may change. The website itself can be opened without paying, but AI replies require a configured provider key and may be subject to provider limits.

## Run locally

1. Extract the ZIP.
2. Open the project folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Add your provider key to `AI_API_KEY` in `.env`. Keep this key on the server; never put it in `public/`.
6. Run `npm start`.
7. Open `http://localhost:3000`.

## Environment variables

- `AI_BASE_URL`: OpenAI-compatible API base URL.
- `AI_API_KEY`: secret API key.
- `AI_MODEL`: model name supported by your provider.
- `PORT`: server port.

## Deploy free test version on Render

1. Create a GitHub account and a new **private** repository.
2. Upload the contents of this project folder to that repository. Do not upload `.env`; it is excluded by `.gitignore`.
3. Create a free account on Render and connect GitHub.
4. In Render choose **New → Web Service**, then connect the repository.
5. Set **Build Command** to `npm install` and **Start Command** to `npm start`.
6. Choose the **Free** instance for testing.
7. Add environment variables in Render's Environment section: `AI_BASE_URL`, `AI_API_KEY`, and `AI_MODEL`.
8. Deploy. Render will provide an HTTPS `onrender.com` address.

Free Render web services sleep after 15 minutes without traffic and may take about a minute to wake. The free service filesystem is temporary, so this app keeps chat history in each visitor's browser rather than on the server. This free tier is suitable for a prototype, not a guaranteed always-on production service. See Render's current [free service limits](https://render.com/docs/free).

Never upload `.env` or commit API keys. Use HTTPS for microphone permissions and PWA installation.

## Android

Open the deployed HTTPS URL in Chrome. Use browser menu → **Add to Home screen** or **Install app** if offered. Allow microphone access when prompted.

## Privacy

- Chat history and optional display name are stored in this browser's localStorage.
- Messages are sent to the configured AI provider through this app's backend when you request an AI response.
- The provider processes prompts according to its own privacy and retention policy. Do not send passwords, financial secrets or sensitive personal information.
- Use Settings → delete history to clear this browser's stored chat data.

## API

- `GET /api/health`: app and AI configuration status.
- `POST /api/chat`: accepts `{ "messages": [{"role":"user|assistant","content":"..."}], "mode":"normal|comedy" }`.

## Test checklist

- [ ] `npm install` completes.
- [ ] `npm start` serves the homepage.
- [ ] `/api/health` returns JSON.
- [ ] With a valid provider key, send a Hausa message and receive an answer.
- [ ] Try microphone input in a supported browser over HTTPS.
- [ ] Test speech output on the target Android phone.
- [ ] Install PWA from Chrome.
