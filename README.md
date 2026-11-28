# MenuMate AI — Render deployment package

This package contains the responsive website and FastAPI AI menu scanner.

## Publish on Render
1. Upload these files to the ROOT of a new GitHub repository (e.g. `menumate-ai`).
2. In Render, select **New > Blueprint** and connect that GitHub repository.
3. Render will read `render.yaml` to create the Python web service.
4. Provide `OPENAI_API_KEY` as a **secret environment variable** in Render, not in GitHub or `index.html`.
5. Confirm the deployment succeeds, then open the Render service URL.
6. Check `/health` returns `{"status":"ok"}` and upload a test menu image.

The `starter` plan in `render.yaml` is a paid plan. Review Render's displayed prices before approving creation. If desired, edit the plan according to available options.

Notes:
- No live URL is created by this package. Deployment requires authorization in your hosting account.
- API usage is billed separately by the OpenAI API provider.
- The frontend first tries `/api/scan`; when the AI service is unavailable, it may attempt browser-based OCR.
- Test multiple languages, prices and currency before relying on outputs.
- Before public launch: add API rate limits and cost caps, image/data retention notice, privacy policy, security monitoring and request-size restrictions.
- The currency rates shown are the latest provider-published rates, not tick-by-tick FX quotes.
