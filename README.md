# HOLOCRON 2026 Track 3 — CP Auditor

## Quick start (Windows)
1. Extract this ZIP. Open the CP-Auditor folder.
2. Open `index.html` in Chrome to use preset demos or offline drafting. The existing Tailwind CDN/fonts need internet for styling.
3. Enter **Binary Search** and a difficulty, click **Generate offline**. The three selections choose first occurrence, frequency or last occurrence variants, not genuinely calibrated difficulty levels. Arrays, trees and brackets reuse the original seeded demos. Other topics require AI.
4. Edit the six artifact tabs. Run Full Audit performs local completeness checks for custom problems. Existing preset audits use simulations, not compiled C++.

## Enable AI (optional)
Use Node.js 20 or newer; no npm packages are required. Open PowerShell inside this folder. Get a Gemini key from https://aistudio.google.com/app/apikey. Select an available model in your account from https://ai.google.dev/gemini-api/docs/models.

```powershell
$env:GEMINI_API_KEY = 'YOUR_API_KEY'
$env:CP_MODEL = 'YOUR_AVAILABLE_GEMINI_MODEL_ID'
node server.js
```

Open http://127.0.0.1:8765 in Chrome. Generate with AI creates a draft from any topic and difficulty. AI Audit reviews the six artifacts and estimates difficulty. Suggested full-text replacements require confirmation and invalidate the old review. Re-run AI Audit after changes. Export Markdown Report saves findings. The key stays on the local server. Do not submit confidential contest problems to an external provider without permission. Provider charges/quotas may apply.

The backend supports an alternate OpenAI-compatible endpoint through `CP_API_URL`, `CP_API_KEY` and `CP_MODEL` environment variables. Default is the Gemini compatibility endpoint documented at https://ai.google.dev/gemini-api/docs/openai.

## Limitations
- Prototype, not a production contest approval system. No actual compiler execution, sandbox, differential testing or empirical rating calibration is implemented. AI audit is advisory; sample checks for custom problems are explicitly unverified. The readiness score is a heuristic, not a guarantee.
- Original preset simulation and fixes are retained and may contain weaknesses. Offline templates and AI outputs need independent review.
- No API key is included. Live AI integration requires your credentials and has not been tested against a live provider.
- No student-facing live-contest integration; intended for problem setters before publication.
