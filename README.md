# MenuMate — Currency Selection & Culinary AI Translation

This version adds explicit source-currency selection (including an Auto-detect option), target-currency conversion, and a professional culinary translation prompt on the FastAPI backend.

## Deploy to existing Render site
Upload the files in this ZIP to the root of `zzzed-24/menumate-ai` on GitHub, overwriting the existing files, then commit on `main`. Render is configured to auto-deploy new commits. No API key belongs in GitHub; keep `OPENAI_API_KEY` in Render Environment.

## Test checklist
1. Upload a menu **without a currency symbol**, e.g. the 9-item starters menu; the source currency should remain unconfirmed until selected.
2. Choose **CAD** as the menu currency and **CNY** as the converted currency. Dish prices and order subtotal must retain CAD, with CNY estimate below.
3. Change source currency to USD and verify conversion updates.
4. Set translation language to Chinese and run AI recognition on the same image. 'Tuna Carpaccio' should be translated as thinly sliced tuna and never beef.
5. Verify the menu includes all nine dishes and pairs the correct 30,28,24,12,29,29,22,26,24 menu prices.

Rates come from an external rates provider and are latest published, not real-time bank settlement quotes. Menu extraction still requires human verification for unusual typography, ingredients and allergy safety. To change target translation after scanning with AI, re-run recognition.
