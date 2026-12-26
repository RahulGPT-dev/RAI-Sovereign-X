# RAI Sovereign X Mobile + Crypto v0.2

## What's actually included
- Responsive, static mobile PWA-style UI (manifest; no offline service worker).
- Private notes stored only in browser localStorage. **Not encrypted**; avoid sensitive data.
- Local Web Crypto SHA-256 file integrity calculator; file bytes never uploaded.
- Public Bitcoin/Ethereum transaction explorer links (no wallet keys or transactions).
- Optional FastAPI gateway with bearer token, default-deny external AI, public-only checkbox.
- OpenAI and DeepSeek backend adapters only. Claude and Gemini are visible but **not implemented** in this release; selecting them returns a clear error.

## Android deployment (GitHub Pages + optional backend)
1. Download ZIP and extract with Android Files.
2. Create a new GitHub repository; upload contents of `frontend/` to the repository root (index.html and manifest.webmanifest). Use a **public** repo only for this non-secret frontend.
3. In GitHub repository Settings > Pages, select Deploy from a branch > main / root. Open the generated HTTPS Pages URL in Chrome; menu > Add to Home screen.
4. Hash calculator and local notes work without backend. HTTPS is required for browser crypto.
5. For AI API features, deploy `backend/` in a **separate** private repository on a Python-compatible hosting provider. Build `pip install -r requirements.txt`, start `uvicorn main:app --host 0.0.0.0 --port $PORT` (run from backend directory). Set `RAI_ACCESS_TOKEN` to a long random token, `ALLOWED_ORIGINS` to exact GitHub Pages origin (e.g. https://username.github.io), `ENABLE_EXTERNAL_AI=true`, and the chosen API key. Do not place keys in frontend or GitHub repository.
6. Set the HTTPS backend URL and token in mobile UI. Token stays in the current input and is **not persisted** by this app. Public-only confirmation required.

## Security limitations — important
This is an **educational prototype**, not production-secure. Bearer token in a mobile browser, missing server-side DLP, no per-user MFA, no rate limiting, no spending enforcement, and third-party hosting are all risks. Public-only checkbox is not proof that a prompt contains no private data. For the user's absolute no-private-data-outbound requirement, do not enter private data into public prompt; avoid enabling AI until stronger controls exist. If private data must never reach cloud servers, don't use cloud-hosted notes or send private content to this backend. Browser localStorage may be exposed by compromised browser extensions, malicious scripts or device compromise.

No blockchain writes, smart contracts, crypto purchases, wallets, or automatic model upgrades are performed. Hashing does not establish authenticity unless the expected hash came from a trusted independent source. External provider prompts are processed by those providers. External AI service usage may cost money. Do not expose API keys or token in screenshots.
