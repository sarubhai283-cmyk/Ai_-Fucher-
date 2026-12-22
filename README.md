# AI Fetcher — Website Prototype

A responsive, dark neon-themed front-end prototype for AI Fetcher.

## Run locally
Open `index.html` in a modern browser. No build step is required.

## Included
- Responsive landing page inspired by the supplied AI Fetcher banner
- Two workflows: AI Image Generator and AI Video Studio
- Prompt input and optional reference image upload
- Video settings for duration, voice style, narration language, music, environmental sound and lip-sync priority
- Front-end validation and creation-brief preview

## Important: connect real generation services
This project is a front-end prototype. The Generate button currently validates the prompt and displays the selected brief; it does not create actual media.

To enable real generation:
1. Create a backend (for example, Node.js/Express or serverless functions).
2. Add provider API keys as server-side environment variables only.
3. Add endpoints such as `POST /api/images`, `POST /api/videos`, and status/result endpoints.
4. Connect the front-end Generate button to those endpoints.
5. For video with voice/music/lip-sync, use a video generation provider plus speech, music and audio/video synchronization services. Availability depends on the providers and their APIs.

Never expose secret API keys in `index.html` or other browser-delivered files.
