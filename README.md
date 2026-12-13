# SprintSignal AI — Project Health Analyst

A lightweight AI-assisted program delivery review tool. It sends project context and raw status updates to the Google Gemini API and generates an evidence-labelled executive review, risk register, dependency analysis, decision log, and 7-day action plan.

## Run locally
1. Open `index.html` in a modern browser.
2. Create an API key in Google AI Studio: https://aistudio.google.com/app/apikey
3. Paste the key into the app, enter sample project updates, and run the review.

## Publish a live demo
- Create a public GitHub repository named `sprintsignal-ai`.
- Upload `index.html` and this README.
- In GitHub, open **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
- GitHub Pages will show the public URL after deployment.

## Architecture
Browser UI → Gemini API (`gemini-2.5-flash`) → structured program review.
No backend, database, analytics, or persistence is included in this prototype.

## Security and limitations
- The API key is entered by the user and held only in page memory; this app does not write it to local storage.
- A browser-only API integration is suitable for a personal prototype, not a production multi-user service. For production, move the API call behind a backend and store the key in a server-side secret manager.
- AI outputs can be incomplete or incorrect. Validate status, dates, owners, dependencies and mitigations against source records.
- This tool does not automatically connect to Jira, Confluence, email, or project systems.

## Suggested portfolio description
Designed and built SprintSignal AI, a browser-based AI project health analyst using Google Gemini. It transforms unstructured program updates into an evidence-labelled executive summary, prioritized risk register, dependency review, decision log and measurable 7-day action plan. Focused on practical TPM governance, traceability and human validation of AI-generated recommendations.
