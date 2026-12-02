# Pelleto — Airgun Shooting website

Responsive static landing-page starter for Pelleto by MUC Shooting.

## Files
- `index.html` — product homepage
- `styles.css` — responsive design
- `script.js` — mobile navigation and footer year
- `assets/pelleto-home.jpg` — user-provided app menu screenshot
- `assets/pelleto-range-game.jpg` — user-provided simulated range screenshot
- `assets/pelleto-rifle-setup.jpg` — user-provided equipment setup screenshot
- `privacy.html` — privacy policy draft
- `refund.html` — refund policy draft

## Before publishing
1. Replace `YOUR_SUPPORT_EMAIL` with a real support email in all pages.
2. Confirm the Bangladesh price; the page currently says “Price to be announced”.
3. Add the approved bKash merchant payment link/instructions after account approval.
4. Complete the Privacy Policy to accurately describe app data collection, storage, analytics, weather services and any account/backend processing.
5. Complete the Refund Policy and ensure it complies with applicable consumer law.
6. Add Google Play/store links only after the listing is published.
7. Check all screenshots, descriptions and claims against the current app build.

## Payments and security
This starter does not collect payments, verify transactions, deliver APK files or activate licences. The purchase button currently opens an email enquiry. Replace it only after bKash merchant onboarding and a tested payment/delivery process. Never put payment API secrets in frontend files or in the Android APK. Do not activate access solely from a customer-submitted screenshot or unverified transaction ID.

## Deploy using Cloudflare Pages
1. Push this folder to a GitHub repository.
2. In Cloudflare, open Workers & Pages → Create → Pages → Connect to Git.
3. Select the repository.
4. For a plain static site, leave the build command empty and set the output directory to the repository root (`/`) as prompted by Cloudflare.
5. Deploy, then add your custom domain in the Pages project settings and follow its DNS instructions.
