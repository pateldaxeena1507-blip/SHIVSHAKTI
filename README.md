# Shiv Shakti Enterprise — Pure HTML, CSS & JavaScript Website

Complete, production-ready website for **Shiv Shakti Enterprise** (Furniture Contractor & Complete Furniture Solutions), led by **Jay Jadvani**, built with **pure HTML5, CSS3, and vanilla ES6 JavaScript** in `frontend/` and a **pure JavaScript Node.js + Express** API in `backend/`.

---

## Folder Structure

```text
shiv shakti/
├── frontend/                  # Pure static HTML / CSS / JavaScript website (no build step!)
│   ├── index.html             # Home page
│   ├── about.html             # About Us page
│   ├── services.html          # Residential & Commercial Services (12 services)
│   ├── projects.html          # Filterable Portfolio + Keyboard Lightbox
│   ├── why-choose-us.html     # 6 Key Advantages & Trust Strip
│   ├── contact.html           # Contact Info, Inquiry Form, Map & Business Hours
│   ├── 404.html               # Custom 404 page
│   ├── sitemap.xml / robots.txt
│   ├── css/styles.css         # Complete responsive CSS3 design system
│   ├── js/
│   │   ├── config.js          # Brand name, contact details, placeholders, stats, testimonials, form keys
│   │   ├── data.js            # SERVICES (12) & PROJECTS (12) data arrays
│   │   └── main.js            # Header scroll, mobile menu, filters, lightbox, slider, form validation
│   └── assets/                # Brand logos, favicons, and og-image.png
├── backend/                   # Pure JavaScript Express API
│   ├── src/
│   │   ├── index.js           # Express server entry
│   │   ├── routes/            # /api/health, /api/inquiries, /api/catalog/services
│   │   ├── storage/           # JSON inquiry store (backend/data/inquiries.json)
│   │   └── validators/        # Zod inquiry validation + honeypot spam protection
│   └── .env.example
└── README.md
```

---

## 1. How to Run Both Frontend & Backend Together

From the `backend/` folder (`cd backend`):
```powershell
cd backend
npm install
npm start
```
*(Or `npm run dev` for auto-reload while editing.)*

This single command starts **both** the backend API and the `frontend/` HTML/CSS/JS website at the same time:
- **Website (Frontend):** [http://localhost:3000](http://localhost:3000) (also available at [http://localhost:5000](http://localhost:5000))
- **Backend API:** [http://localhost:5000/api/health](http://localhost:5000/api/health)

You can also run `npm start` from the root `shiv shakti` folder.

---

## 2. How to Edit Business Details, Projects & Services

- **Business details & placeholders:** Edit `frontend/js/config.js` (`SITE_CONFIG`, `STATS`, `TESTIMONIALS`, `PROCESS_STEPS`).
- **Projects & Services:** Edit `PROJECTS` and `SERVICES` in `frontend/js/data.js`.

---

## 3. Setting Up the Contact Form (SMTP Email, Web3Forms, or WhatsApp)

1. **Direct Email via SMTP (Recommended when running `backend/`):**
   - In `backend/.env`, set `SMTP_USER=pateldaxeena1507@gmail.com`, `SMTP_TO=pateldaxeena1507@gmail.com`, and `SMTP_PASS=<16-char Gmail App Password>` (generated from Google Account → Security → 2-Step Verification → App Passwords).
   - Restart `cd backend; npm start` — you will see `SMTP email: connected and ready to send inquiries`.
2. **Web3Forms / Formspree (For static-only hosting without `backend/`):**
   - Set `web3FormsKey` or `formspreeUrl` under `SITE_CONFIG.formConfig` in `frontend/js/config.js`.
3. **WhatsApp Fallback:** Always active via the **"Send on WhatsApp"** button.

---

## 4. Deploying Full-Stack (Frontend + API) on Vercel

The repository includes `vercel.json`, `api/index.js`, and root `package.json` configured for one-click Vercel deployment:

1. Push your repository to GitHub.
2. Import the repository in **Vercel** (`Framework Preset: Other` — enforced automatically via `"framework": null` in `vercel.json`, and leave Build Command empty so Vercel uses `outputDirectory: "frontend"` and deploys the functions inside `/api/` directly).
3. In Vercel → **Project Settings → Environment Variables**, add:
   - `SMTP_USER` (e.g. `shivshaktienterprise2101@gmail.com`)
   - `SMTP_PASS` (your Gmail App Password)
   - `SMTP_TO` (e.g. `shivshaktienterprise2101@gmail.com`)
   - *(Optional)* `WEB3FORMS_ACCESS_KEY` if you also want Web3Forms fallback.
4. Click **Deploy** — clean URLs (`/`, `/about`, `/services`, `/projects`, `/why-choose-us`, `/contact`) and `/api/*` routes (`/api/health`, `/api/inquiries`) work automatically.
