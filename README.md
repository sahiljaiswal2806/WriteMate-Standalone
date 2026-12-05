# WriteMate — Standalone Marketplace Frontend

A responsive, bilingual-ready, static HTML/CSS/JavaScript demonstration of the WriteMate student-support marketplace. Built with HTML5, CSS3, Bootstrap 5 and Bootstrap Icons. No Next.js, Supabase, backend, build step or package installation is required.

## Run locally

1. Download and extract the ZIP.
2. Open `index.html` in a modern browser, or serve this folder with any static server (recommended for consistent browser behavior):
   - `python -m http.server 8080`
   - Visit `http://localhost:8080`
3. Use the navigation to explore the marketplace. Register a demo account to open the dashboard.

## Included experience

- Landing page and service categories
- Writer directory with search, category/language/price filters and sorting
- Writer profiles, services, reviews and save/favorite interactions
- Service request submission with required academic-integrity acknowledgement
- Student and writer role demo registration and login
- Dashboard with request statuses, saved writers and account summary
- English/Hindi language toggle (core navigation labels)
- Notifications modal, Bootstrap toasts, responsive navigation and mobile bottom bar
- About, contact, FAQ, terms, privacy and academic integrity pages
- Realistic sample profiles, service menus, reviews and requests

## Demo behavior and data

Browser-side state is stored in `localStorage` under `wm_*` keys. Favorites, demo user profile, language selection and service requests persist in the current browser. The login flow is intentionally simulated: any valid email and password of at least six characters can enter the demo. It does not authenticate against a server. Never enter real passwords, payment information or sensitive personal information.

Sample people, testimonials, service rates and requests are illustrative demo data, not verified provider listings or actual customer reviews. Images are loaded from Unsplash; Bootstrap, Bootstrap Icons and Google Fonts are loaded from CDNs, so internet access is needed for those external assets.

## Business rules represented

- Writers set their own service prices.
- WriteMate platform commission: 5% of completed service transactions.
- Writer share: 95%, before applicable payment-processing charges and taxes.
- No payment collection, escrow, payment gateway, refunds or payouts are implemented.

## Academic integrity

The request flow requires users to acknowledge the integrity policy. WriteMate supports tutoring, concept explanations, proofreading, editing feedback, transcription of user-owned/authorised content, document formatting, study notes and research skills. It must not be used for plagiarism, impersonation, exam cheating, fabricated citations or dishonest completion of graded work.

## Deploy to Vercel (static)

This is a static site. Import the repository/folder into Vercel and choose **Other** as the framework preset (or leave framework detection disabled). Set the project root to this folder and leave Build Command and Output Directory empty/default. `index.html` is at the project root. The included `vercel.json` rewrites clean paths to the static entry point; app navigation itself uses hash routes so refreshes work on static hosting.

You can also deploy the folder to GitHub Pages, Netlify or any static host.

## Project structure

```text
writemate-standalone/
├── index.html
├── README.md
├── vercel.json
└── assets/
    ├── app.js
    └── styles.css
```

## Production-readiness notes

This is a frontend prototype, not a production marketplace. Before launch, implement secure server-side authentication and authorization, a database, provider onboarding/verification, moderation and reporting, payment gateway integration with signed server-side webhooks, refunds and payout reconciliation, privacy/retention controls, transactional notifications, accessibility and security testing, and legally reviewed India-specific marketplace, consumer, tax and grievance policies. Do not rely on localStorage for identity, permissions, money or authoritative request status.
