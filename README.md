# FIXIT.AI

AI-powered device and household appliance repair assistant. This starter application includes customer, technician and admin workflows, SQLite persistence, AI diagnosis with a safe rules-based fallback, image upload, technician search, booking, reviews and dashboards.

## Requirements
- Node.js 20 LTS or newer
- npm
- VS Code

## Run on Windows / PowerShell

1. Extract the ZIP.
2. Open the extracted `FIXIT-AI` folder in VS Code.
3. In the VS Code terminal, run:

   ```powershell
   npm run install:all
   ```

4. Copy `.env.example` to `server/.env` and optionally add your OpenAI API key. The server reads `server/.env` and the root `.env`.
   ```powershell
   Copy-Item server/.env.example server/.env
   ```
   If that file is not present, create `server/.env` manually from the root `.env.example`.

5. Start both applications:
   ```powershell
   npm run dev
   ```

6. Open the **Local** URL printed by Vite in the terminal. If port 5173 is already occupied, Vite automatically uses another port (for example, http://localhost:5174).

Backend health check: http://localhost:5000/api/health

## Demo accounts
The database seeds these local demo accounts on first start:
- Admin: `admin@fixit.local` / `Admin123!`
- Technician: `tech@fixit.local` / `Tech123!`
- Customer: `user@fixit.local` / `User123!`

Change demo passwords and remove demo accounts before deploying publicly.

## AI configuration
Set `OPENAI_API_KEY` in `server/.env` to enable OpenAI-powered diagnosis. Without a key, the app uses a local rules-based fallback and clearly labels the result. The key is only read by the backend and is never sent to the browser.

## Google Maps
Nearby technician search works with stored service locations and optional latitude/longitude. Set `GOOGLE_MAPS_API_KEY` only if you later add a Maps frontend integration. The app currently does not require it to run.

## Main features
- Registration, login, logout and role-based access
- Customer dashboard and profile
- Appliance diagnosis by text and optional uploaded image
- Safe troubleshooting suggestions and indicative cost estimates
- Diagnosis history
- Technician profiles and verification status
- Technician appointment booking with overlap prevention
- Technician job status updates
- Admin overview, technician verification and booking management
- In-app notifications and reviews for completed jobs

## Project structure
- `client/` React + Vite frontend
- `server/` Express API, SQLite database, uploads and AI service

## Important safety and production notes
- AI diagnosis is informational, not a confirmed repair diagnosis.
- Never open high-voltage appliances, bypass safety interlocks, or attempt gas/electrical repairs. Use a qualified technician.
- Cost estimates are configurable demo estimates, not live market quotations.
- The included session store is in-memory for local development. Before production, use a persistent session store, HTTPS, secure cookie settings, backups, monitoring, and a managed database.
- Technician locations and contact information are demo records. Do not treat demo listings as real service providers.
- Review the security configuration and replace demo credentials before deployment.
