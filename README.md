# WolfPaqApps

A collection of open-source, vibe-coded apps and tools built by **NewGENSCo**.

## Apps Included

| App | Description | Tech Stack | Status |
| :--- | :--- | :--- | :--- |
| **[Voice Translator](./voice-translator)** | Real-time speech-to-text and Gemini-powered voice translation app | React, TypeScript, Vite, Node/Express, Firebase | Ready |

## How to Run an App

1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate into the app folder (for example, `voice-translator`):
   ```bash
   cd WolfPaqApps/voice-translator
   ```
3. Install dependencies and configure environment variables:
   ```bash
   npm install
   cp .env.example .env
   ```
   *(Open `.env` and add your Gemini API key and Firebase config.)*
4. Start the app:
   ```bash
   npm run dev
   ```

## License
Distributed under the terms in `LICENSE`.
