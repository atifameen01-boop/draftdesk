# DraftDesk Web
Use a modern browser. Open index.html locally or host as described below. No Python or build step. Use Try example, choose a style, open Connection, supply credentials, click Done and then Edit with Gemini. The writing sample is optional. Export before refreshing. Text only, 16,000 characters per draft.

## Vercel with server key (recommended for personal use)
1. Extract the archive. Create a GitHub repository and upload index.html, README.md, vercel.json and the api folder containing edit.js at repository root. Never commit credentials.
2. In https://vercel.com/new import that repository. Use Other, repository root, no framework build, default output. No dependencies needed.
3. Under Environment Variables add GEMINI_API_KEY from https://aistudio.google.com/apikey and APP_PASSWORD (generate a unique random 32-character alphanumeric password). Optionally set GEMINI_MODEL (default gemini-3.6-flash). Deploy. Redeploy after changing variables.
4. Open your deployment. Choose Connection > Private server and enter APP_PASSWORD, never your Google key in that field. On custom domains select this mode manually.
5. Test with a short example. A 401 indicates wrong password, 503 indicates missing configuration, 429 indicates quota. The password gates the API only. The HTML is public unless you enable deployment protection. Keep access private, set usage limits and add rate limiting before wider sharing. Do not distribute the password publicly.

## GitHub Pages or standalone
Upload only index.html to your repository root. Under Settings > Pages choose Deploy from a branch, main and / (root), then Save. Open the Pages URL after deployment. Choose Personal API key and enter your own key. Each user needs their own key. For local use open index.html in a recent browser. If browser origin restrictions block requests use Vercel instead.
The browser sends personal keys directly to Google's API. They are accessible to the browser and page scripts. Only use a trusted copy. Never embed a key in HTML. Use a restricted key and monitor usage. Browser password managers may offer to save credentials.

## Limits
Requests include your draft and optional sample. Private server requests pass through Vercel to Google. Review provider terms and costs before use. Do not enter sensitive or identifiable material. The app does not intentionally persist drafts or credentials. Check every edit manually. The comparison checks sequences of simple numeric tokens and bracketed numeric citations only. It cannot verify meaning, references, units or scientific accuracy. No detector score is predicted or guaranteed. Follow relevant disclosure policies.
