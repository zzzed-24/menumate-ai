# MenuMate — Minimal Black/White + Violet (v4)

## What's new
- Replaced landing page's Japanese sample order/phone with an uncluttered hero. Fresh visitors see an empty menu panel until uploading a photo.
- Near-monochrome design with restrained purple accent. Responsive desktop and mobile styling.
- Independent UI language and menu translation language selection remain.
- Tax presets: Custom, Included (0%), Ontario 13%, Alberta 5%, Québec 14.975%. All are editable estimates, not location detection. Tax rules can vary by item and establishment.
- Optional tip presets 0/10/15/18/20% or a custom percentage, calculated on the pretax subtotal.
- Final order total = subtotal + estimated tax + estimated tip; converted totals use latest retrieved published rate.

## Deploy
Unzip, upload **individual files** to the root of your GitHub repository `zzzed-24/menumate-ai` and commit, replacing existing files. Render auto-deploys on a new commit. Do not upload ZIP directly and never put your OPENAI_API_KEY in GitHub.

## Test
1. On initial load, no sample dishes are visible.
2. Upload a menu, select source and destination currency and add a dish to your order.
3. Select Ontario 13%, then choose 15% tip. For a 100.00 subtotal, tax 13.00, tip 15.00, total 128.00.
4. Change tax and tip manually and confirm both totals update.
5. Verify mobile layout and different interface languages.

Tax presets are indicative for ordinary taxable restaurant meals, not verified location-specific tax advice. Some food types, discounts, existing service charges and tax-included menus differ. Currency conversion and final bills are estimates.
