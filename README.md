# MOÏSE — Wear the Difference

Collection 01 / Foundations · GitHub Pages concept storefront

This is a self-contained HTML/CSS/JavaScript prototype of the public storefront, not a live e-commerce backend. It uses 46 concept style records from the final brand blueprint, existing mockup references, responsive catalogue filters, product variants, saved designs, preview cart, and a browser-local catalogue editor. It works without a build step or third-party dependencies. The existing 29 style concepts, 12 new accessory/footwear records and five new streetwear editions form the 46 records; the illustrated blazers supplement existing IDs. Four legacy prices are illustrative USD; unconfirmed prices are blank. Sizes and colours are proposed. Images are concept references and are not mapped one-to-one to variants. Some accessory imagery depicts a colour/style family, not exact approved photography. Unillustrated pieces have placeholders. The production documents and private details are intentionally not included.

## Open locally
Open `index.html` or, from this folder, run `python -m http.server 8000` and open `http://localhost:8000`. Browser local storage saves wishlist, bag and local catalogue changes. Storage may be restricted when opening a file directly; a local server is recommended.

## Publish this prototype to GitHub Pages
1. Extract the ZIP. Create a new GitHub repository (e.g., `moise-storefront`).
2. Upload the contents of the extracted folder, not the ZIP itself; ensure `index.html` is at the repository root. Commit to `main`.
3. Go to repository Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/(root)` → Save. Requires a repository/plan eligible for Pages. The site is publicly accessible once published. Do not include secrets or private files.
4. Open the published Pages URL shown in GitHub. This preview does not accept payments, contact information or orders. For the production app, use Lovable and its supported hosting or a frontend host plus backend.

## Catalogue and administration
Click Catalogue editor (demo) in the footer. Add or edit concepts, upload a local image up to 1 MB, set proposed colours/sizes/designs, update illustrative price, or hide products. Changes affect only that browser; there is no login or server. Export JSON for reference and update `data/catalog.json` and `data/catalog.js` deliberately when publishing shared static data. The JS file is the static runtime's seed. Do not use the editor for real inventory or sensitive data.

## Lovable workflow (recommended for live business)
Copy the complete text in `LOVABLE_PROMPT.txt` into a new Lovable project. Supply `data/catalog.json` and the relevant `assets/` images, using the platform's supported upload workflow. Use this site as visual/functional reference. Once the Lovable build exists, use Lovable's GitHub connection to export/sync its generated project to a repository as permitted by the current product. Keep this independent static starter in a separate repository; do not overwrite generated Lovable code with it or assume direct repo import. Review Lovable docs and GitHub settings.

## Before launch
- Approve final vector monogram/wordmark, product photography, SKU catalogue, graded size guides, materials, prices, stock and release assortment.
- Choose official currency, market, contact channels, delivery/return rules and policies.
- Implement real database, staff authorization, customer authentication, secure image uploads, inventory and transactional order/payment workflows. See complete master prompt for architecture and acceptance criteria.
- Configure payment provider, verify server-side webhooks and live stock/prices, test authorization, refunds and failure states. Never commit secrets.
- Replace illustrative data and remove local demo editor from live customer site. Publish only approved product details. Ensure domain, trademark and privacy requirements are addressed.

## Files
`index.html`, `style.css`, `app.js` — functional responsive storefront prototype. `data/catalog.json` — portable seed catalogue; `data/catalog.js` — runtime seed. `assets/` — local concept imagery; `LOVABLE_PROMPT.txt` — full production build specification. `.nojekyll` — static Pages publishing support.

No backend account, payment provider, domain, GitHub repository or Lovable project has been created by these files. The preview is not production-ready.

## Validation performed
JavaScript syntax checks, 46 unique style IDs, all referenced local asset paths and catalogue data checks passed. Interactive browser testing was attempted but blocked by the environment’s browser policy; complete end-to-end checks on your own device before publishing.
