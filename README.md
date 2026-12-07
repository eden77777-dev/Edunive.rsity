# Eden University — Student Portal

A 100% static, self-contained web application for **Eden University** with an embedded Base64 logo and zero backend or build dependencies.

## Features
- **Static & Self-Contained:** Everything (HTML, CSS, JavaScript, and the Eden University logo) is permanently hardcoded inside `index.html`.
- **Login Authentication:** Validates credentials client-side and maintains session state until sign-out.
- **Student Profile & Photo Upload:** Includes an interactive student photo placeholder above the student's profile details (`Panashe Mafuku`, ID `2024010153`, Course `Diploma in Nursing`, Fees `9,500` Fully Paid).
- **Examination Results:** Clearly displays all 6 module grades with color-coded badges and print support.
- **Password Management:** Allows updating the portal password directly from the dashboard.

## Default Login Credentials
- **User ID:** `2024010153`
- **Password:** `Mafuku`

## Repository & Deployment
1. Upload `index.html`, `README.md`, and `.nojekyll` directly to the root of your GitHub / GitLab / Bitbucket repository.
2. Enable **GitHub Pages** (Settings → Pages → Deploy from branch `main` / root) or deploy on **Netlify** / **Vercel** / **Cloudflare Pages** — no build step required.
