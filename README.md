# MenuMate v4.3 — Brand refresh

This update adds the generated dining icon and MenuMate logo assets, browser favicon, iPhone home-screen icon, and refreshed header and footer logo. The existing menu recognition, translation, ordering, tax, tips and currency code remains in place.

## Update the existing site

1. Unzip this package.
2. In the existing `zzzed-24/menumate-ai` GitHub repository, upload **all files in the root** and overwrite `index.html`, `server.py`, `README.md` as needed. Keep the icon PNG and ICO files in the root alongside them.
3. Commit changes. Render auto-deploys on the `main` branch.
4. Verify the latest deploy is Live, then visit the site's main page and `/favicon-32.png`.
5. Hard-refresh the browser and optionally reopen the tab to refresh its cached favicon.

The footer credits **Designed and built by Jingxuan Zhu**. No user-facing AI-building attribution is added. The recognition service backend still uses the server-side OpenAI API as before; this is not changed by the visual update.

Your site URL remains `https://menumate-ai-3zm9.onrender.com`.
